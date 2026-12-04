# Chapter 9: Design a Web Crawler

## Introduction
A **web crawler**, also called a spider or robot, discovers and collects web content: pages, images, videos. This chapter designs a scalable crawler for **search engine indexing**.

### Applications of Web Crawlers
1. **Search Engine Indexing:** Collect pages to build searchable indexes (e.g., Googlebot).
2. **Web Archiving:** Preserve web data for later use (e.g., US Library of Congress).
3. **Web Mining:** Extract knowledge from web data (e.g., financial analysis of shareholder reports).
4. **Web Monitoring:** Detect copyright or trademark infringements.

### Design Challenges
A good crawler needs:
- **Scalability:** Billions of pages, so parallelize.
- **Robustness:** Handle bad HTML, crashes, and malicious links.
- **Politeness:** Don't flood servers with requests.
- **Extensibility:** Support new content types with minimal changes.

---

## Step 1: Understanding the Problem

### Requirements
1. Crawl **1 billion web pages per month** (400 pages/second, peak 800 QPS).
2. **HTML only**.
3. Track new and updated pages.
4. Ignore duplicate content.
5. Store crawled data for **5 years**, about 30 PB.

---

## Step 2: High-Level Design

### Components
<p align="center">
<img src="./images/web-crawler-architecture.png" alt="Web Crawler Architecture" width="700">
</p>

1. **Seed URLs:** Where the crawler starts.
    - Pick them carefully: a good seed set lets the crawler reach as many links as possible.
    - Can be split by locality (popular sites per country) or by topic.
    - Strategies: categorize by locality or topic (e.g., sports, healthcare).

2. **URL Frontier:** Stores URLs waiting to be downloaded.
   - Implemented as a **FIFO queue**.

3. **HTML Downloader:** Downloads pages for the URLs the frontier hands out.

4. **DNS Resolver:** Turns URLs into IP addresses.

5. **Content Parser:** Validates and parses pages.
   - Malformed pages are discarded.

6. **Content Seen?:** Detects duplicate content by comparing hash values of two pages.

7. **Content Storage:** HTML pages go on disk. Popular content is kept in memory to cut latency.

8. **URL Extractor:** Pulls new links out of parsed pages.

9. **URL Filter:** Drops blacklisted or erroneous URLs.

10. **URL Seen?** Tracks visited URLs so none is processed twice.

11. **URL Storage:** Holds the URLs already visited.


---

### Workflow
1. Put the **Seed URLs** into the URL Frontier.
2. **HTML Downloader** fetches URLs and gets their IPs from the DNS Resolver.
3. **Content Parser** validates the page and passes it to "Content Seen?".
4. If the content is new, the **URL Extractor** pulls out its links.
5. Filter the links, keep the unseen ones, and add them to the URL Frontier.


---

## Step 3: Deep Dive into Key Components
### DFS/BFS
-  The web is a directed graph: pages are nodes, hyperlinks (URLs) are edges.
-  BFS is the usual choice. DFS isn't ideal because the depth can get very large.
-  Plain BFS ignores URL priority. Pages differ in quality and importance.


### URL Frontier
- **Politeness:** 
    - Only one request per host at a time, with a delay between two download tasks.
    - Map hostnames to queues and to worker (download) threads.
    - Each worker thread has its own FIFO queue and only downloads URLs from that queue.

        <img src="./images/politeness.png" alt="Politeness" width="500">

    - **Queue router:** Makes sure each queue (b1, b2, … bn) only holds URLs from one host.
    - **Mapping table:** Maps each host to a queue.
    - **Queue selector:** Each worker thread is tied to one FIFO queue and only downloads from it. The queue selector handles that.
    - **Worker thread 1 to N.** A worker downloads pages from the same host one after another. A delay can go between two downloads.

- **Priority:** 
    - Give important pages higher priority (e.g., by PageRank or update frequency).

        <img src="./images/prioritizer.png" alt="Politeness" width="500">
    
    - **Prioritizer:** Takes URLs as input and computes their priorities.
    - **Queue f1 to fn:** Each queue has a priority. High-priority queues are picked with higher probability.
    - **Queue selector:** Picks a queue at random, biased toward higher-priority queues.
    - **Front queues:** handle prioritization
    - **Back queues:** handle politeness

- **Freshness:** Recrawl based on update history or importance.


### HTML Downloader
- **Robots.txt:** Follow the rules in each site's robots.txt.
- **Performance Optimizations:**
  1. Distributed crawling across multiple servers.
  2. A **DNS cache** to avoid repeated lookups.
  3. Crawl servers spread geographically for faster downloads.
  4. A short timeout so slow or unresponsive servers don't hold things up.

### Robustness
1. **Consistent Hashing:** Spread load across servers.
2. **Error Handling:** Handle exceptions so they don't crash the system.
3. **Data Validation:** Check content integrity.

### Extensibility
- Add modules for new content types (e.g., PNG downloader, web monitor).
- Example: plug in a module that watches web content for copyright violations.

    <img src="./images/extensibility.png" alt="Politeness" width="600">
---

### Avoiding Problematic Content
1. **Duplicate Content:** Detect with hash comparisons.
2. **Spider Traps:** Avoid infinite loops, e.g. with a URL length limit.
3. **Data Noise:** Filter out content with no value, like ads or spam.

---

## Step 4: Wrap Up
### Takeaways
1. A crawler has to balance scalability, robustness, politeness, and extensibility.
2. **Politeness** stops servers being overloaded. **Priority** gets important pages crawled first.
3. Storage and error handling matter a lot at this scale.

### Additional Considerations
- **Server-Side Rendering:** Handle dynamic content generated by JavaScript or AJAX.
- **Anti-Spam Measures:** Exclude low-quality or irrelevant pages.
- **Database Sharding:** Scale the data layer with replication and sharding.
- **Horizontal Scaling:** Stateless servers make it easy to scale crawl jobs.
- **Analytics:** Collect and analyze data.

