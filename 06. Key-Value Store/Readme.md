# Chapter 6: Design a Key-Value Store

## Introduction
A **key-value store** is a non-relational database that stores data as key-value pairs. Each key is unique, and values are looked up by key. This chapter designs a scalable, highly available distributed key-value store that supports:
- `put(key, value)` to insert data.
- `get(key)` to retrieve data.

### Design Goals
- Small key-value pairs (<10 KB).
- Big data, with high availability and scalability.
- Automatic scaling and tunable consistency.
- Low latency.

---

## Single Server Key-Value Store
### Implementation
- A **hash table** holding key-value pairs in memory.
- Optimizations:
  - Data compression.
  - Keep less frequently accessed data on disk.

### Limitation
One server's memory is limited, so scaling needs a **distributed approach**.

---

## Distributed Key-Value Store
A **distributed key-value store** partitions data across multiple servers and has to deal with the trade-offs of the **CAP theorem**.

### CAP Theorem
1. **Consistency:** All clients see the same data at the same time.
2. **Availability:** The system answers every request, even if some nodes are down.
3. **Partition Tolerance:** The system keeps working despite network partitions.

**Trade-off:** CAP says only two of the three can be guaranteed.

<p align="center">
  <img src="./images/cap.png" alt="CAP" width="400">
</p>

#### System Types:
- **CP Systems:** Consistency and partition tolerance, giving up availability (e.g., banking systems).
- **AP Systems:** Availability and partition tolerance, giving up consistency (e.g., eventual consistency).
- **CA Systems:** Consistency and availability, giving up partition tolerance.

    **Network failure is unavoidable, so a distributed system must tolerate partitions. That means a CA system can't exist in real-world applications.**

    Partitions are inevitable in a distributed system, and when one happens we have to choose between consistency and availability. For example, if node n3 goes down, 
    data written to n1 or n2 can't reach n3. And if data is written to n3 but not yet propagated to n1 and n2, then n1 and n2 have stale data.

    <p align="center">
    <img src="./images/server-down.png"  alt="Server down" width="400">
    </p>
    
- With a CP system, we must block all writes to n1 and n2 to avoid inconsistency.
- With an AP system, the system keeps accepting reads, even though they might return stale data. 
For writes, n1 and n2 keep accepting them,
and the data is synced to n3 when the partition is resolved.

---

## System Components
### 1. Data Partitioning
- **Technique:** Consistent hashing spreads data evenly across servers.
- **Advantages:**
  - Automatic scaling when servers are added or removed.
  - Heterogeneity through virtual nodes. A server's number of virtual nodes is proportional to its capacity.

### 2. Data Replication
- Replicate data across `N` servers for high availability.
- The N servers are picked by walking clockwise from the key's position on the ring and taking the first N servers to store copies. With virtual nodes, place replicas in distinct data centers for reliability.

    <p align="center">
    <img src="./images/data-replication.png" alt="Data replication" width="300">
    </p>

### 3. Consistency
Data is replicated at multiple nodes, so replicas have to be kept in sync.
- **Quorum Consensus:**
  - `N`: Total replicas.
  - `W`: Write quorum size. A write counts as successful once W replicas acknowledge it.
  - `R`: Read quorum size. A read counts as successful once at least R replicas have responded.
  - **Rule:** `W + R > N` ensures strong consistency.
  - Choosing W, R and N is a typical trade-off between latency and consistency. 

    <p align="center">
    <img src="./images/quorum-consensus.png"   alt="Quorum consensus" width="400">
    </p>
    
    - R = 1 and W = N: optimized for fast reads.
    - W = 1 and R = N: optimized for fast writes.
    - W + R > N: strong consistency is guaranteed (usually N = 3, W = R = 2).
    - W + R <= N: strong consistency is not guaranteed.

- **Models**:
  - **Strong Consistency:** A read returns the value from the most recent write.
  - **Weak Consistency:** Later reads may not see the most recent value.
  - **Eventual Consistency:** Given enough time, all updates propagate and all replicas are consistent.


### 4. Inconsistency Resolution
Replication gives high availability but can leave replicas inconsistent. Versioning and
vector clocks are used to deal with that.
- **Versioning:** 
    - Use **vector clocks** to track data versions and resolve conflicts.
    - Versioning means treating each data modification as a new immutable version of the data.
        <div>
        <img src="./images/consistent-server.png"   alt="Consisten hashing" width="400">
        <img src="./images/inconsistent-server.png"   alt="Inconsistent server" height="230">
        </div>
    
    - Server 1 changes the name, and server 2 also changes the name. The two changes happen at the same time. Now there are conflicting values, called versions v1 and v2.


- **Vector Clock**
    1. **Setup**: A vector clock is a [server, version] pair attached to a data item. It can be used to check
        whether one version precedes, succeeds, or conflicts with another.
        - Assume a vector clock written as D([S1, v1], [S2, v2], …, [Sn, vn]). If data item D is written to server
        Si, the system must do one of the following.
        - Where: `D` is the data item. `Si` is the server identifier. `vi` is the version counter for the data at server `Si`.

    2. **Updating the Vector Clock:**  When a data item is modified at a server:
        - If the server is already in the vector clock, its version counter is incremented.
        - Otherwise, a new entry is added to the vector clock.

    3. **Conflict Detection:**
        - **No Conflict:** Version X is an ancestor of version Y if all counters in X are less than or equal to those in Y.
        - **Conflict Exists:** Two versions are siblings if there is at least one counter in Y that is less than its counterpart in X.

    4. **Conflict Resolution:** When sibling versions are detected, the system relies on application-specific logic or the client to reconcile the data.

        <p align="center">
        <img src="./images/vector-clock.png"  alt="Server hashing" width="500">
        </p>

- **Challenges:**
  - More complexity for clients.
  - The vector clock can grow large with many updates, so you need a way to trim it.


### 5. Handling Failures

#### a. Failure Detection
One server saying another is down isn't enough. Usually you need at least two independent sources of information to mark a server down.
- **Gossip Protocol:**
    <div style="margin-left:3rem">
        <img src="./images/gossip-protocol.png"  alt="Gossip protocol" width="600">
    </div>

    - Each node keeps member IDs and heartbeat counters.
    - Each node periodically increments its own heartbeat counter.
    - Each node periodically sends heartbeats to a set of random nodes.
    - If a member's heartbeat hasn't increased for longer than a predefined period, the member is
    considered offline.



#### b. Temporary Failures
- **Sloppy Quorum:** Use healthy nodes to keep operating temporarily.
        <p align="center">
        <img src="./images/sloppy-quorum.png"   alt="Sloppy Quorum" width="400">
        </p>

    - Once failures are detected, the system needs a mechanism to stay available.
    - Instead of enforcing the quorum requirement, the system picks the first W healthy servers for writes and the first R
    healthy servers for reads on the hash ring. 
    - Offline servers are ignored. If a server is unavailable, another server handles its requests temporarily.


- **Hinted Handoff:** Offline servers catch up on changes when they recover.
    - When the down server comes back up, the changes are pushed back to it to restore consistency.

#### c. Permanent Failures
- Use **Merkle Trees** to synchronize replicas efficiently.
    A **Merkle Tree** (or hash tree) is a data structure for detecting and resolving inconsistencies between replicas during permanent failures. 

- How it works
    1. **Structure:**
        - **Leaf Nodes** store the hash of individual data blocks.
        - **Non-Leaf Nodes** store the hash of their child nodes.
        - The **root hash** represents the combined state of all data in the tree.

    2. **Building a Merkle Tree:**
        - **Step 1:** Divide the key space into buckets.
            
            <img src="./images/key-bucket.png"   alt="Key Bucket" width="500">

        - **Step 2:** Hash each key in a bucket using uniform hashing.

            <img src="./images/hash-key-bucket.png"   alt="Hash Key Bucket" width="500">

        - **Step 3:** Create a single hash for each bucket.
        
            <img src="./images/hash-bucket.png"   alt="Hash Bucket" width="500">

        - **Step 4:** Combine bucket hashes to compute higher-level hashes, up to the root hash.

            <img src="./images/merkel-tree.png"   alt="Merkel Tree" width="500">



    3. **Synchronization:**
        - To synchronize two replicas:
            - Compare their root hashes.
            - If the root hashes match, the replicas are consistent.
            - If they differ, compare child hashes recursively to find the inconsistent buckets.
        - Only the inconsistent data is synchronized.

- Advantages
    - **Efficiency:** Only inconsistent data is synchronized, so less data is transferred.
    - **Scalability:** Works for large datasets with little synchronization overhead.
    - **Reliability:** Keeps replicas consistent.


### 6. Handling Data Center Outages
- Replicate data across multiple data centers so the system stays available during outages.

---

## Write and Read Paths
### 1. Write Path (Based on Cassandra architecture)

<div style="margin-left:3rem">
    <img src="./images/write-path.png"   alt="Hash Bucket" width="500">
</div>

- Persist the write in a **commit log**.
- Save the data to a **memory cache**.
- When the cache is full, flush the data to an **SSTable** (Sorted String Table) on disk.

   

### 2. Read Path
<div style="margin-left:3rem">
    <img src="./images/read-path.png"   alt="Hash Bucket" width="500">
    <img src="./images/read-path-without-cache.png"   alt="Hash Bucket" width="500">
</div>

- Check the **memory cache** for the data.
- If it isn't there, use a **Bloom Filter** to find which SSTables hold it.
- Retrieve the data and return it.


---

## Final Architecture

<p align="center">
<img src="./images/final-architecture.png"   alt="Hash Bucket" width="500">
</p>


-  Clients talk to the key-value store through two simple APIs: get(key) and put(key,
value).
- A coordinator is a node that acts as a proxy between the client and the key-value store.
- Nodes are distributed on a ring using consistent hashing.
- The system is fully decentralized, so nodes can be added and removed automatically.
- Data is replicated at multiple nodes.
- There is no single point of failure, since every node has the same set of responsibilities.
