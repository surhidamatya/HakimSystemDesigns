# Chapter 15: Design Google Drive

## Introduction
Google Drive is a cloud file storage and sync service. Users store, access, and share files from different devices. This chapter designs a scalable version with:
- **File Upload and Download**
- **File Sync Across Devices**
- **File Sharing**
- **File Revision History**
- **Notifications for Edits, Deletes, and Shares**

---

## Step 1: Understanding the Problem

### Requirements
#### Functional Requirements:
- Upload and download files.
- Sync files across multiple devices.
- Keep file revisions.
- Share files with permissions.
- Send notifications on file edits, deletions, and shares.

#### Non-Functional Requirements:
- **Reliability:** Data loss is unacceptable.
- **Fast Sync Speed:** Slow sync annoys users.
- **Bandwidth Efficiency:** Don't waste data.
- **Scalability:** 10 million daily active users (DAU).
- **High Availability:** Keep running through server failures or network issues.

### Constraints and Assumptions
- Users get **10 GB free space**.
- Maximum file size: **10 GB**.
- Average file upload size: **500 KB**.
- Upload frequency: **2 files per day per user**.
- Total storage required: **500 PB** (50 million signed-up users × 10 GB).

---

## Step 2: High-Level Design
### Single-Server Setup
A basic setup:
1. **Web Server:** Handles uploads and downloads.
2. **Metadata Database:**  keeps track of metadata like user data, login info, file info.
3. **Storage Directory:** Holds files, organized by namespaces.


<div style="margin-left:3rem">
    <img src="./images/namespaces.png" alt="Namespaces" width="400" />
</div>

- A web server and a directory called drive/ as the root directory for uploaded files. 
- Under drive/ is a list of directories called namespaces. 
- Each namespace holds all the uploaded files for one user. 
- A file or folder is uniquely identified by joining the namespace and the relative path.


Fine as a starting point, but it won't scale.

#### APIs
1. **Upload a file to Google Drive:** Two types of upload
    - Simple upload: for small files.
    - Resumable upload: 
        - Endpoint: https://api.example.com/files/upload?uploadType=resumable
        - Send the initial request to get the resumable URL.
        - Upload the data and monitor the upload state
        - If the upload is interrupted, resume it.
2. **Download a file from Google Drive:** 
    -  Endpoint: https://api.example.com/files/download
3. **Get file revisions:**
    - Endpoint: https://api.example.com/files/list_revisions

### Moving to Distributed Systems

#### Improvements:
1. **Sharding:** Split storage across servers by `user_id`.
2. **Amazon S3:** Scalable, redundant file storage with cross-region replication.

    <img src="./images/replication.png" alt="Replication" width="600" />
     
3. **Load Balancer:** Spread traffic across multiple web servers.
4. **Metadata Database Replication:** Sharding and replication keep the database available.


#### Sync Conflicts:
In a large storage system like Google Drive, sync conflicts happen now and then.
A conflict happens when two users change the same file or folder at the same time.

<div style="margin-left:5rem">
<img src="./images/sync-conflicts.png" alt="Sync Conflicts" width="600" />
</div>

- In the example, user 1 and user 2 try to update the same file at the same time, but the system processes user 1's file first.
- User 1's update goes through, but user 2 gets a sync conflict. 
- The system shows both copies: user 2's local copy and the latest version from the server.
- User 2 can merge the two files, or override one version with the other.

### Improved design
<div style="margin-left:5rem">
<img src="./images/high-level-design.png" alt="High Level Design" width="500" />
</div>

1. **User Interaction:** Users reach the app from a browser or mobile app.

2. **Block Servers:**
   - Files are split into blocks of **4 MB** (maximum), each with a unique hash value.
   - Blocks are stored independently in cloud storage (e.g., Amazon S3).
   - To rebuild a file, join its blocks in order.

3. **Cloud Storage:** Blocks are stored here for scalability and redundancy.

4. **Cold Storage:** Inactive files move here to reduce costs.

5. **Load Balancer:** Spreads requests evenly across API servers.

6. **API Servers:**
   - Handle user authentication, profile management, and file metadata updates.
   - Handle every workflow except uploading.

7. **Metadata Database and Cache:**
   - Holds metadata for users, files, blocks, and versions.
   - Frequently accessed metadata is cached.

8. **Notification Service:**
   - A **publisher/subscriber system** that tells clients about file changes (add, edit, delete).
   - Clients can then pull the latest updates.

9. **Offline Backup Queue:** Holds file change info for offline clients, so they can sync when they come back online.

---

## Step 3: Design Deep Dive

### Metadata Database
Highly simplified version, showing only the most important tables and fields.
#### Schema Design:
- **User Table:** User profiles and preferences.
- **File Table:** File metadata (e.g., size, name, path).
- **Block Table:** The blocks of each file, for rebuilding files.
- **File Version Table:** File revision history.

<div style="margin-left:5rem">
<img src="./images/metadata-database.png" alt="Metadata Database " width="500" />
</div>

---

### File Upload Flow

1. **File Upload:**
   - The block server splits the file into blocks, compresses them, and encrypts them.
   - Blocks are uploaded to block servers and stored in S3.
2. **Metadata Upload:**
   - The client sends metadata to the API server.
   - Metadata is stored in the database with status `pending`.
3. **Completion:**
   - S3 triggers a callback that sets the file status to `uploaded`.
   - The notification service informs the relevant users.


<div style="margin-left:5rem">
<img src="./images/upload-flow.png" alt="Upload Flow " width="500" />
</div>


---

### File Sync
1. **Delta Sync:** Transfer only the modified blocks, not the whole file.

    <div style="margin-left:2rem">
    <img src="./images/delta-sync.png" alt="Delta Sync" width="400" />
    </div>

2. **Compression:** Blocks are compressed with an algorithm chosen by file type. 
3. **Conflict Resolution:**
   - The first version processed wins.
   - Conflicting versions are saved separately for the user to resolve.

<div style="margin-left:5rem">
<img src="./images/file-sync.png" alt="File Synce " width="400" />
</div>

---

### File Download Flow
A download starts when a file is added or edited somewhere else. A client finds out in one of two ways:
- If client A is online when another client changes a file, the notification service tells client A.
- If client A is offline, the change is saved to the cache. When client A is back online, it pulls the latest changes.

Once a client knows a file has changed, it first requests metadata through the API servers, then
downloads the blocks to rebuild the file.

1. **Trigger:** The notification service tells the client about the file update.
2. **Metadata Fetch:** The client gets the updated metadata through the API.
3. **Block Download:** The client downloads the updated blocks from block servers and rebuilds the file.


<div style="margin-left:3rem">
<img src="./images/download-flow.png" alt="Upload Flow " width="600" />
</div>


---

### Notification Service
1. **Purpose:** Keeps clients up to date on file changes.
2. **Mechanism:** **Long polling** for asynchronous notifications.
3. **Example:** When a file is added, edited, or deleted, notifications go to all relevant clients.


---

### Storage Optimization
1. **De-duplication:** Remove duplicate blocks at the account level by comparing hashes.
2. **Versioning Strategy:**
   - Limit how many revisions are saved.
   - For frequently edited files, keep the recent versions.
3. **Cold Storage:** Move rarely accessed files to cheaper storage (e.g., Amazon S3 Glacier).

---

### Failure Handling
1. **Load Balancer Failure:** The secondary load balancer takes over.
2. **Block Server Failure:** Pending tasks are reassigned to other servers.
3. **Metadata Database Failure:**
   - Promote a slave node to master.
   - Redirect traffic to the remaining replicas.
4. **Cloud Storage Failure:** Cross-region replication provides the unavailable files.
5. **Notification Service Failure:** Clients reconnect to other servers.

