# Chapter 14: Design YouTube

## Introduction
YouTube is a huge video streaming platform with uploads, playback, and other interactions. This chapter designs a scalable video streaming system with these core features:
- **Fast video uploads**
- **Smooth video streaming**
- **Ability to change video quality**
- **Low infrastructure cost**
- **High availability and reliability**

### Statistics (2020)
- **2 billion monthly active users**
- **5 billion videos watched per day**
- **37% of mobile internet traffic comes from YouTube**
- Available in **80 languages**
- **$15.1 billion ad revenue** in 2019

---

## Step 1: Understand the Problem and Scope

### Core Functionalities
1. Upload videos
2. Watch videos

### Supported Platforms
- Mobile apps, web browsers, and smart TVs

### Assumptions
- **Daily Active Users (DAU):** 5 million
- **Average Video Size:** 300 MB
- **Upload Limit:** Max 1 GB per video
- **Daily Storage Need:** 150 TB
- **CDN Costs:** 5 million * 5 videos * 0.3GB * $0.02 =  $150,000/day (using Amazon CloudFront)

---

## Step 2: High-Level Design

### Components

<div style="margin-left:3rem">
    <img src="./images/high-level-design.png" alt="High Level Design" width="400">
</div>

1. **Client:** Smartphones, computers, TVs.
2. **CDN (Content Delivery Network):** Stores and streams videos.
3. **API Servers:** Handle every user interaction except video streaming (e.g., uploads, metadata updates).
4. **Metadata Database:** Stores video metadata (e.g., title, description, size).
5. **Original Storage:** Blob storage for uploaded videos.
6. **Transcoding Servers:** Convert videos into multiple resolutions and formats.
7. **Transcoded Storage:** Blob storage for transcoded videos.


---

### Core Workflows
#### 1. Video Uploading Flow
- **Parallel Processes:**
  1. Upload the video to original storage.
  2. Update video metadata in the database.

- **Video Upload (Steps):**

    <div style="margin-left:3rem">
        <img src="./images/video-uploading-flow.png" alt="Video Upload Flow" width="500">
    </div>

    - [1] Videos are uploaded to blob storage. 
    - [2] Transcoding servers convert videos to multiple formats.
    - [3] Once transcoding is complete, two steps run in parallel.
        - [3a] Transcoded videos are sent to transcoded storage.
        - [3b] Transcoding completion events are queued in the completion queue. 
    - [3a.1] Videos are distributed to the CDN. 
    - [3b.1] Completion handlers update metadata and inform users. 



- **Metadata Upload (Steps):**

    <div style="margin-left:3rem">
        <img src="./images/metadata-upload.png" alt="Metadata Upload" height="500">
    </div>

    - In parallel, the client sends a request to update the video metadata 
    - The request has the video metadata: file name, size, format, etc.
    
       


#### 2. Video Streaming Flow

<div style="margin-left: 3em;">
  <img src="./images/video-streaming-flow.png" alt="Video Streaming Flow" height="400">
</div>

- Videos stream straight from the CDN, from edge servers, to keep latency low.
- Popular streaming protocols: MPEG_DASH, Apple HLS, Adobe HDS.
-  *Different streaming protocols support different video encodings and playback players.*


---

## Step 3: Design Deep Dive

### Video Transcoding
#### Why
1. Raw video takes a lot of storage space. Transcoding reduces it.
2. Makes video work across devices and browsers.
3. Adapts video quality to network conditions.

#### Components
- **Container:** Holds video, audio, and metadata (e.g., MP4, AVI).
- **Codecs:** Compression and decompression algorithms (e.g., H.264, VP9).

#### Directed Acyclic Graph (DAG) Model
<div style="margin-left: 3em;">
    <img src="./images/dag-video-transcoding.png" alt="DAG Video Transcoding" width="600">
</div>

- Transcoding is computationally expensive and slow.
- The DAG model defines tasks like encoding, thumbnail generation, and watermarking.
- It allows a lot of parallelism in video processing.


- The original video is split into video, audio, and metadata. 
    - Video encodings: videos are converted to different resolutions, codecs, and bitrates.
    - Thumbnail: uploaded by the user, or generated automatically by the system.
    - Watermark: an image overlay on the video with identifying information about it.

---

### Video Transcoding Architecture

<div style="margin-left: 3em;">
<img src="./images/video-transcoding-architecture.png" alt="Video Transcoding" width="600">
</div>

1. **Preprocessor:** Splits videos into smaller chunks (GOP alignment). Four responsibilities.

    <div style="margin-left: 3em;">
        <img src="./images/dag-config.png" alt="DAG Config" width="500">
    </div>

    - Video splitting: the video stream is split, or split further, into smaller Group of Pictures (GOP) alignment.
    - It splits videos by GOP alignment for old clients.
    - It generates the DAG from configuration files that client programmers write. 
    - It stores GOPs and metadata in temporary storage. If encoding fails, the system can retry from the persisted data.


2. **DAG Scheduler:** Organizes tasks into sequential or parallel stages.
    <div style="margin-left: 3em;">
        <img src="./images/dag-scheduler.png" alt="DAG Scheduler" width="500">
    </div>

    - It splits a DAG into stages of tasks and puts them in the task queue in the resource manager. 
    - Stage 1: video, audio, and metadata.
    - In stage 2 the video file is split into two tasks: video encoding and thumbnail. 


3. **Resource Manager:** Manages resource allocation. It has 3 queues and a task scheduler.
    <div style="margin-left: 3em;">
        <img src="./images/resource-manager.png" alt="Resource Manager" width="700">
    </div>

    - Task queue: priority queue of tasks waiting to run.
    - Worker queue: priority queue with worker utilization info.
    - Running queue: the tasks currently running and the workers running them.
    - Task scheduler: picks the best task/worker pair and tells that worker to run the job.


4. **Task Workers:** Do the transcoding and other operations.
    <div style="margin-left: 3em;">
        <img src="./images/task-worker.png" alt="Task Worker" width="250">
   </div>

    - Different task workers can run different tasks 


5. **Temporary Storage:** Holds intermediate data for retries.
    - Which storage system to use depends on data type, data size, access frequency, data life span, etc. 
6. **Output:** Transcoded videos, ready for distribution.


---

## System Optimizations

### Speed Optimizations
1. **Parallel Video Uploads:** Split videos into smaller chunks for faster, resumable uploads.

    <img src="./images/video-split.png" alt="Video Split" width="600">

2. **Distributed Upload Centers:** Use CDNs as upload hubs close to users.
3. **Parallel Processing:** Decouple modules with message queues for high parallelism.

    <img src="./images/message-queue1.png" alt="Message Queue" width="600">
    <img src="./images/message-queue2.png" alt="Message Queue" height="170" width="500">

### Safety Optimizations
1. **Pre-Signed URLs:** Only authorized users can upload videos.

    <img src="./images/pres-signed-urls.png" alt="Pre Signed" width="500">

2. **Protect Videos:**
   - **DRM Systems** (e.g., Apple FairPlay, Google Widevine).
   - **AES Encryption.**
   - **Watermarking.**

### Cost-Saving Optimizations
1. Serve only popular videos from the CDN. Less popular ones come from high-capacity servers.
2. Encode on demand for rarely watched videos.
3. Regionalize video distribution based on popularity.
4. Build custom CDNs and partner with ISPs to cut bandwidth costs.

---

## Error Handling
### Recoverable Errors
- Retry failed uploads, transcoding, or resource allocation tasks.

### Non-Recoverable Errors
- Stop processing malformed videos and return error codes.

