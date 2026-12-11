# Chapter 11: Design a News Feed System

## Introduction
A **news feed system** shows a constantly updating list of posts (status updates, photos, videos, links) from the people a user is connected to. Facebook's news feed, Instagram's feed, and Twitter's timeline are examples. This chapter designs a scalable one.

---

## Step 1: Understanding the Problem

### Requirements
1. **Platform:** Web and mobile apps.
2. **Features:**
   - Users can publish posts.
   - Users can see friends' posts in their news feed.
3. **Sorting:** Reverse chronological order, to keep it simple.
4. **Scale:**
   - Up to 5,000 friends per user.
   - 10 million daily active users (DAU).
   - Feeds can contain text, images, and videos.

---

## Step 2: High-Level Design

### Overview
Two flows:
1. **Feed Publishing:** A user publishes a post. It's written to the database and pushed to friends' feeds.
2. **News Feed Building:** A user fetches their feed, built by aggregating friends' posts in reverse chronological order.

---

### News Feed APIs
1. **Feed Publishing API:**
   - **Endpoint:** `POST /v1/me/feed`
   - **Params:** `content` (post text) and `auth_token` (authentication).

2. **News Feed Retrieval API:**
   - **Endpoint:** `GET /v1/me/feed`
   - **Params:** `auth_token` (authentication).

---

### Feed Publishing

   <div style="margin-left:3rem">
      <img src="./images/feed-publishing.png" alt="Feed Publishing" width="400">
   </div>

1. **User Interaction:** The user publishes a post through the feed publishing API.
2. **Load Balancer:** Spreads traffic across web servers.
3. **Web Servers:** Authenticate requests and route them to services.
4. **Post Service:** Stores the post in the database and cache.
5. **Fanout Service:** Pushes the post into friends' news feeds in the cache.
6. **Notification Service:** Notifies friends.

---

### News Feed Building

   <div style="margin-left:3rem">
      <img src="./images/news-feed-building.png" alt="News Feed Building" width="400">
   </div>

1. **User Interaction:** The user requests their feed through the retrieval API.
2. **Load Balancer:** Spreads traffic across web servers.
3. **Web Servers:** Forward requests to the news feed service.
4. **News Feed Service:** Gets post IDs from the news feed cache, then fetches the full posts from the database or cache.

   
---

## Step 3: Design Deep Dive

### Feed Publishing Deep Dive
1. **Web Servers:**
   - Authenticate users with `auth_token`.
   - Apply rate limits to stop spam.

2. **Fanout Service:**
   - **Fanout on Write:** Push posts to friends' feeds at write time.
     - **Pros:** Real-time updates, fast feed retrieval.
     - **Cons:** Expensive for users with many friends.
   - **Fanout on Read:** Pull posts at read time.
     - **Pros:** Good for inactive users.
     - **Cons:** Slower feed retrieval.
   - **Hybrid Approach:** Push for most users, pull for users with lots of connections (e.g., celebrities).

        <img src="./images/feed-publishing-deep-dive.png" alt="Feed Publishing Deep Dive" width="500">

    The **fanout service** works like this:

    1. **Fetch Friend IDs:** Get the friend list from a graph database.
    2. **Filter Friends from Cache:** Check user settings in the cache and drop some friends (e.g., muted friends, selective sharing preferences).
    3. **Send to Message Queue:** Send the filtered friend list and the new post ID to a message queue.
    4. **Fanout Workers:** Workers read from the queue and update the news feed cache. The cache stores `<post_id, user_id>` mappings, not full user and post objects, to save memory.
    5. **Store in News Feed Cache:** Append the new post ID to each friend's news feed cache. A configurable limit keeps only recent posts, since most users look at the latest content, and that keeps cache memory under control.

        <img src="./images/fanout-service.png" alt="Fanout Service" width="500">

## News Feed Retrieval Deep Dive

### Cache Architecture
The cache has five layers:
1. **News Feed Cache:** Post IDs, for quick retrieval.
2. **Content Cache:** Post details (popular posts in a hot cache).
3. **Social Graph Cache:** User relationship data.
4. **Action Cache:** User actions (likes, replies, shares).
5. **Counter Cache:** Counts for likes, replies, followers, etc.

    <img src="./images/cache-architecture.png" alt="Cache Architecture" width="500">
---

## Optimizations

### Scaling
1. **Database Scaling:**
   - Horizontal scaling and sharding.
   - Read replicas for high-traffic queries.
2. **Stateless Web Tier:** Keep web servers stateless so they scale horizontally.

### Caching
1. Keep frequently accessed data in memory.
2. Cache layers cut latency and database load.

### Reliability
1. **Consistent Hashing:** Spread requests evenly across servers.
2. **Message Queues:** Decouple components and buffer traffic.

### Monitoring
1. Track QPS (queries per second) and latency.
2. Watch cache hit rates and adjust configuration to match.
