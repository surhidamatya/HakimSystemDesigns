# Chapter 7: Design a Unique ID Generator in Distributed Systems

## Introduction
This chapter designs a **unique ID generator** for distributed systems. Traditional auto-increment keys don't work well in a distributed setup because of scaling and synchronization problems. The goal is unique, sortable, 64-bit numerical IDs with these requirements:
- IDs must be **unique** and **ordered by date**.
- IDs must fit in **64 bits**.
- The system should generate **over 10,000 IDs per second**.

---

## Step 1: Understanding the Problem
### Basic Requirements
- IDs must be unique and numerical, and fit in 64 bits.
- IDs increase with time but not necessarily by `+1`.
- IDs should be sortable by date.
- The system must handle high throughput (10,000 IDs/sec).

---

## Step 2: High-Level Design Options
### 1. Multi-Master Replication
- **Approach:** Use the database `auto_increment` feature, but step by `k` instead of 1 (k = number of servers).

    <p align="left">
    <img src="./images/multi-master.png"  alt="Multi Master" width="400">
    </p>

- **Drawbacks:**
  - Hard to scale across data centers.
  - IDs don't always increase with time.
  - Doesn't scale well when servers are added or removed.

### 2. UUID (Universally Unique Identifier)
- **Approach:** 
    - Each server generates 128-bit unique identifiers on its own using UUID.
    - No coordination between servers is needed.

        <p align="left">
        <img src="./images/uuid.png"  alt="UUID generator" width="600">
        </p>

- **Advantages:**
  - No coordination between servers.
  - Scales easily with web servers.
- **Drawbacks:**
  - Longer than the 64-bit requirement.
  - IDs aren't sortable by time and may be non-numeric.


### 3. Ticket Server
- **Approach:** A centralized database server increments and hands out IDs.

    <p align="left">
    <img src="./images/ticket-server.png"  alt="UUID generator" width="500">
    </p>

- **Advantages:**
  - Simple to implement for small systems.
  - Generates numeric IDs.
- **Drawbacks:**
  - Single point of failure.
  - Synchronization is hard with multiple servers.

### 4. Twitter Snowflake Approach
- **Approach:** 

    <div style="margin-left:3rem">
      <img src="./images/twitter-snowflake.png"  alt="Snowflake approach" width="500">
    </div>
    <div style="margin-left:3rem">
      <img src="./images/snowflake-id-breakdown.png"  alt="Snowflake ID breakdow" width="500">
    </div>

    - Divide the ID into sections to get uniqueness and scalability.
    - **Sign Bit (1 bit):** Always `0`. Could potentially be used to distinguish signed and unsigned numbers.
    - **Timestamp (41 bits):** Milliseconds since a custom epoch (Twitter's default is `1288834974657`, equivalent to Nov 04, 2010, 01:42:54 UTC). This makes IDs time-ordered.
    - **Datacenter ID (5 bits):** Identifies up to `2^5 = 32` datacenters.
    - **Machine ID (5 bits):** Identifies up to `2^5 = 32` machines within each datacenter.
    - **Sequence Number (12 bits):** Counts IDs generated on a machine within the same millisecond, up to `2^12 = 4096` per millisecond. The sequence resets to `0` every millisecond.



- **Advantages:**
    - **Scalability:** Handles 10,000+ IDs per second across multiple servers.
    - **Time-Order:** IDs are sortable by time.
    - **Decentralization:** No single point of failure.


## Step 3: Additional Considerations
### 1. Clock Synchronization
- **Challenge:** ID generation assumes the clocks on all servers are synchronized.
- **Solution:** Use **Network Time Protocol (NTP)** to keep drift small.

### 2. Section Length Tuning
- Adjust section sizes (e.g., fewer sequence bits, more timestamp bits) to fit the use case.

### 3. High Availability
- ID generators are mission-critical and must be fault-tolerant.
- Consider redundancy and failover mechanisms.
