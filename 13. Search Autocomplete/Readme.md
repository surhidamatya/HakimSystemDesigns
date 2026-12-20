# Chapter 13: Design a Search Autocomplete System

## Introduction
Autocomplete, also called typeahead or incremental search, suggests completions in real time as the user types in a search box. The system returns the top-k popular suggestions, based on historical query data.

### Features
- Up to **5 autocomplete results**.
- Ranked by **query popularity** (frequency).
- **Lowercase English characters** only.
- Fast (<100 ms) and scalable.

---

## Step 1: Understanding the Problem

### Requirements
1. **Real-Time Suggestions:** Show matches as the user types.
2. **Top-k Results:** Up to 5 results, sorted by popularity.
3. **Scalability:** **10 million DAU**, peak QPS of **48,000**.
4. **High Availability:** Keep working through failures.
5. **Data Growth:** **0.4 GB** of new query data per day.

---

## Step 2: High-Level Design
Two services:
1. **Data Gathering Service:** 
    - Collects user queries and aggregates them into frequencies in real time.
    - Real-time processing doesn't work for large data sets, but it's a fine starting point.


2. **Query Service:** Returns the top-k suggestions for the user's input.

---

### Data Gathering Service
<div style="margin-left:3rem">
    <img src="./images/data-gathering.png" alt="Data Gathering" width="600">
</div>

- Takes query data from analytics logs and updates the frequency table.
- Processes historical data weekly to build a **trie** (prefix tree).




### Query Service
<div style="margin-left:3rem">
    <img src="./images/frequency-table.png" alt="Frequency Table" width="400">
    <img src="./images/basic-search-suggestions.png" alt="Search Suggestions" width="360">
</div>

- Reads the frequency table built by the data gathering service.
- Takes the user's input and gets top-k suggestions from the frequency table using a trie.
- Caching and efficient data structures keep lookups fast.
- Example: when a user types "tw", the top 5 searched queries starting with "tw" are shown.


---

## Step 3: Design Deep Dive

### Trie Data Structure
The **trie** is a tree used to store and look up query strings efficiently.

#### Features
1. **Compact Storage:** Prefixes are stored hierarchically, so there's little redundancy.
2. **Frequency Information:** Each node stores the popularity of its query.

4. **Steps to get top k most searched queries**
   <div style="margin-left:3rem">
      <img src="./images/trie-structure.png" alt="Trie Structure" width="500">
   </div>

    - Find the prefix
    - Traverse the subtree from the prefix node to get all valid children
    - Sort the children and take the top k 


3. **Optimizations:**
   - Cache the top-k queries at each node, so retrieval doesn't traverse the whole trie.

        <img src="./images/cached-trie.png" alt="Cached Trie" width="600">

   - Limit prefix length to shrink the search space. Users rarely type a very long query (say 50).

#### Trie Operations
1. **Create:** 
    - Built weekly from aggregated query data.
    - The data comes from the Analytics Log/DB.
2. **Update:** Rarely updated in real time. A weekly rebuild replaces the old data.
3. **Delete:** 
      <div style="margin-left:3rem">
         <img src="./images/delete-kv.png" alt="Delete KV" width="500">
      </div>

    - Filters remove unwanted or harmful suggestions (e.g., hate speech).
    - A filter layer lets us remove results by different filter rules.
    - The unwanted suggestions are removed physically from the database asynchronously.
    

---

### Query Processing Flow
1. **Prefix Search:**
   - Find the prefix node for the user's input.
   - Traverse its subtree to collect valid suggestions.
2. **Top-k Sorting:**
   - Top-k suggestions are cached at each node, so there's little to sort.
3. **Response Construction:**
   - Build the response from cached data.

---

### Optimizations
1. **Cache at Each Node:**
   - Store the top-k queries so nothing is traversed twice.
2. **Limit Prefix Length:**
   - Cap prefix length at a small value (e.g., 50 characters) for faster lookups.
3. **AJAX Requests:**
   - Lightweight asynchronous requests give real-time responses.
4. **Browser Caching:**
   - Keep autocomplete results in the browser cache for frequently searched terms.

---

### Data Gathering Pipeline
In the high-level design, the trie is updated in real time whenever a user searches. That isn't practical.
- Users may enter billions of queries a day. Updating the trie on every query isn't feasible.
- Top suggestions may not change much once the trie is built.


#### Updated Design

<div style="margin-left:3rem">
   <img src="./images/data-gathering-flow.png" alt="Updated Data Gathering Flow" width="600">
</div>

1. **Analytics Logs:**
   - Raw query data stored as logs, for weekly aggregation.
   - Logs are append-only and not indexed
2. **Aggregators:**
   - Turn logs into frequency tables that the trie can be built from.
   - For real-time applications such as Twitter, aggregate over a shorter interval.
   - In other cases, aggregating once a week is good enough.
3. **Workers:**
   - Asynchronous servers rebuild the trie and save it to persistent storage.
4. **Storage Options:**
    - **Trie Cache**: A distributed cache that keeps the trie in memory for fast reads.
    - **Trie DB** 
        1. **Document Store (e.g., MongoDB)**: A new trie is built every week, so we can take a snapshot of it periodically, serialize it, and store the serialized data in a database like MongoDB
        2. **Key-Value Store:** 
            - Maps prefixes to node data.
            - Every prefix in the trie maps to a key in a hash table.
            - The data on each trie node maps to a value in the hash table.

                <img src="./images/trie-db.png" alt="Trie DB" width="600">
---

### Scalability
1. **Sharding:**
   - Spread trie nodes across servers by prefix range (e.g., `a-m`, `n-z`).
   - Shard further inside a range to even out skewed distributions (e.g., `aa-ag`, `ah-an`).
2. **Load Balancing:**
   <div style="margin-left:3rem">
      <img src="./images/sharding.png" alt="Sharding" width="400">
   </div>

   - A shard map manager routes each request to the right server.


---

## Step 4: Advanced Features

### Multi-Language Support
1. **Unicode Characters:** Use Unicode to support non-English languages.
2. **Country-Specific Tries:** Build a separate trie per country or region.

### Trending Queries
- For real-time events, update trie nodes dynamically or give recent queries more weight.

