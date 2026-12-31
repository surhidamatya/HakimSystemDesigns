# Chapter 21: Ad Click Event Aggregation

## Introduction
**Digital advertising** is a big industry, with Facebook, YouTube, TikTok and others driving it.

So tracking ad click events matters. This chapter designs an **ad click event aggregation** system at Facebook/Google scale.

Digital advertising has a process called **real-time bidding (RTB)**, where ad inventory is bought and sold:

<div style="margin-left:3rem">
    <img src="./images/digital-advertising-example.png" alt="digital-advertising-example" width="500" />
</div>

RTB has to be fast, since it usually happens within a second.
Accuracy matters just as much, because it affects how much money advertisers pay.

From the aggregated click counts, advertisers can adjust things like the target audience and keywords.

---

## Step 1: Understand the Problem and Establish Design Scope
 - C: What is the format of the input data?
 - I: 1bil ad clicks per day and 2mil ads in total. Number of ad-click events grows 30% year-over-year.
 - C: What are the main queries the system needs to support?
 - I: The top ones:
   - Return number of click events for ad X in last Y minutes
   - Return top 100 most clicked ads in the past 1min. Both parameters should be configurable. Aggregation occurs every minute.
   - Support data filtering by `ip`, `user_id`, `country` for the above queries
 - C: Do we need to worry about edge cases? Some I can think of:
   - There might be events that arrive later than expected
   - There might be duplicate events
   - Different parts of the system might be down, so we need to consider system recovery
 - I: Good list, take those into account
 - C: What is the latency requirement?
 - I: A few minutes of e2e latency for ad click aggregation. For RTB it is under a second. A few minutes is fine for aggregation because that data is mostly used for billing and reporting.

### **Functional requirements**
 - Aggregate the number of clicks of `ad_id` in the last Y minutes
 - Return top 100 most clicked `ad_id` every minute
 - Support aggregation filtering by different attributes
 - Dataset volume is at Facebook or Google scale

### **Non-functional requirements**
 - Correctness of the aggregation result matters, since it's used for RTB and ads billing
 - Handle delayed or duplicate events properly
 - Resilience: the system should survive partial failures
 - Latency: a few minutes of e2e latency at most

### **Back-of-the-envelope estimation**
 - 1bil DAU
 - Assuming user clicks 1 ad per day -> 1bil ad clicks per day
 - Ad click QPS = 10,000
 - Peak QPS is 5 times the number = 50,000
 - A single ad click occupies 0.1KB storage. Daily storage requirement is 100gb
 - Monthly storage = 3tb

---

## Step 2: Propose High-Level Design and Get Buy-In
This section covers the query API, the data model and the high-level design.

### **Query API Design**
The API is a contract between client and server. Here the client is the dashboard user: a data scientist/analyst, an advertiser, etc.

Functional requirements again:
 - Aggregate the number of clicks of `ad_id` in the last Y minutes
 - Return top N most clicked `ad_id` in the last M minutes
 - Support aggregation filtering by different attributes

Two endpoints cover these. Filtering is done with query parameters on one of them.

**Aggregate number of clicks of ad_id in the last Y minutes**:

```
GET /v1/ads/{:ad_id}/aggregated_count
```

Query parameters:
 - from - start minute. Default is now - 1 min
 - to - end minute. Default is now
 - filter - identifier for different filtering strategies. Eg 001 means "non-US clicks".

Response:
 - ad_id - ad identifier
 - count - aggregated count between start and end minutes

**Return top N most clicked ad_ids in the last M minutes**

```
GET /v1/ads/popular_ads
```

Query parameters:
 - count - top N most clicked ads
 - window - aggregation window size in minutes
 - filter - identifier for different filtering strategies

Response:
 - list of ad_ids

### **Data model**
The system has raw data and aggregated data.

Raw data looks like this:

```
[AdClickEvent] ad001, 2021-01-01 00:00:01, user 1, 207.148.22.22, USA
```

The same thing in a structured format:
| ad_id | click_timestamp     | user  | ip            | country |
|-------|---------------------|-------|---------------|---------|
| ad001 | 2021-01-01 00:00:01 | user1 | 207.148.22.22 | USA     |
| ad001 | 2021-01-01 00:00:02 | user1 | 207.148.22.22 | USA     |
| ad002 | 2021-01-01 00:00:02 | user2 | 209.153.56.11 | USA     |

The aggregated version:
| ad_id | click_minute | filter_id | count |
|-------|--------------|-----------|-------|
| ad001 | 202101010000 | 0012      | 2     |
| ad001 | 202101010000 | 0023      | 3     |
| ad001 | 202101010001 | 0012      | 1     |
| ad001 | 202101010001 | 0023      | 6     |

`filter_id` is what makes filtering possible.
| filter_id | region | IP        | user_id |
|-----------|--------|-----------|---------|
| 0012      | US     | *         | *       |
| 0023      | *      | 123.1.2.3 | *       |

To return the top N most clicked ads in the last M minutes quickly, we also keep this structure:
| most_clicked_ads   |           |                                                  |
|--------------------|-----------|--------------------------------------------------|
| window_size        | integer   | The aggregation window size (M) in minutes       |
| update_time_minute | timestamp | Last updated timestamp (in 1-minute granularity) |
| most_clicked_ads   | array     | List of ad IDs in JSON format.                   |

Raw data vs aggregated data:
 - Raw data gives you the full data set, and supports filtering and recalculation
 - Aggregated data is a smaller data set with faster queries
 - Raw data means a larger data store and slower queries
 - Aggregated data is derived, so some data is lost

We use both:
 - Keep the raw data for debugging. If there's a bug in aggregation, we can find it and backfill.
 - Store aggregated data too, for faster queries.
 - Raw data can go in cold storage to save cost.

Things to consider when picking the database:
 - What does the data look like? Relational, document or blob?
 - Is the workload read-heavy, write-heavy or both?
 - Are transactions needed?
 - Do the queries rely on OLAP functions like SUM and COUNT?

For raw data, average QPS is 10k and peak is 50k, so it's write-heavy.
Read traffic is low, since raw data is mostly a backup for when something goes wrong.

A relational database can do the job, but scaling the writes is hard.
Cassandra or InfluxDB have better native support for heavy writes.

Another option is Amazon S3 with a columnar format like ORC, Parquet or AVRO. That setup is unfamiliar, so we stick with Cassandra.

For aggregated data the workload is read-heavy and write-heavy. It's read constantly for dashboards and alerts,
and written every minute by the aggregation service.
So we use the same data store (Cassandra) here too.

### **High-level design**
Here's the system:

<div style="margin-left:3rem">
    <img src="./images/high-level-design-1.png" alt="high-level-design-1" width="500" />
</div>

Data flows as an unbounded data stream on both inputs and outputs.

A synchronous sink is a problem: if a consumer crashes, the whole system can stall.
To avoid that we use asynchronous processing, with message queues (Kafka) decoupling consumers and producers.

<div style="margin-left:3rem">
    <img src="./images/high-level-design-2.png" alt="high-level-design-2" width="500" />
</div>

The first message queue stores ad click event data:
| ad_id | click_timestamp | user_id | ip | country |
|-------|-----------------|---------|----|---------|

The second message queue contains ad click counts, aggregated per minute:
| ad_id | click_minute | count |
|-------|--------------|-------|

And the top N clicked ads, also aggregated per minute:
| update_time_minute | most_clicked_ads |
|--------------------|------------------|

The second queue exists to get end-to-end exactly-once atomic commit semantics:

<div style="margin-left:3rem">
    <img src="./images/atomic-commit.png" alt="atomic-commit" width="500" />
</div>

For the aggregation service, the MapReduce framework is a good fit:

<div style="margin-left:3rem">
    <img src="./images/ad-count-map-reduce.png" alt="ad-count-map-reduce" width="500" />
</div>

<div style="margin-left:3rem">
    <img src="./images/top-100-map-reduce.png" alt="top-100-map-reduce" width="500" />
</div>

Each node does one task and sends its result to the downstream node.

The map node reads from the data source, then filters and transforms the data.

For example, the map node can spread data across aggregation nodes by `ad_id`:

<div style="margin-left:3rem">
    <img src="./images/map-node.png" alt="map-node" width="500" />
</div>

We could instead spread ads across Kafka partitions and have the aggregation nodes subscribe directly in a consumer group.
The map node is still useful because it lets us sanitize or transform the data before further processing.

Another reason: we may not control how the data is produced,
so events for the same `ad_id` might land on different partitions.

The aggregate node counts ad click events by `ad_id` in memory, every minute.

The reduce node collects the aggregated results from the aggregate nodes and produces the final result:

<div style="margin-left:3rem">
    <img src="./images/reduce-node.png" alt="reduce-node" width="500" />
</div>

This DAG model follows the MapReduce paradigm. It takes big data and uses parallel distributed computing to turn it into regular-sized data.

In the DAG model, intermediate data is kept in memory, and nodes talk to each other over TCP or shared memory.

Now let's see how the model handles each use case.

**Use-case 1 - aggregate the number of clicks**:

<div style="margin-left:3rem">
    <img src="./images/use-case-1.png" alt="use-case-1" width="500" />
</div>

 - Ads are partitioned using `ad_id % 3`

**Use-case 2 - return top N most clicked ads**:

<div style="margin-left:3rem">
    <img src="./images/use-case-2.png" alt="use-case-2" width="500" />
</div>

 - Here we aggregate the top 3 ads, but it extends to top N easily
 - Each node keeps a heap for fast retrieval of the top N ads

**Use-case 3 - data filtering**:
For fast filtering, we predefine the filtering criteria and pre-aggregate on them:
| ad_id | click_minute | country | count |
|-------|--------------|---------|-------|
| ad001 | 202101010001 | USA     | 100   |
| ad001 | 202101010001 | GBR     | 200   |
| ad001 | 202101010001 | others  | 3000  |
| ad002 | 202101010001 | USA     | 10    |
| ad002 | 202101010001 | GBR     | 25    |
| ad002 | 202101010001 | others  | 12    |

This technique is the **star schema**, widely used in data warehouses.
The filtering fields are called **dimensions**.

Benefits:
 - Simple to understand and build
 - The existing aggregation service can be reused to create more dimensions in the star schema.
 - Access by filtering criteria is fast, since results are pre-calculated

The limitation is that it creates many more buckets and records, especially with lots of filtering criteria.

---

## Step 3: Design Deep Dive
Some of the more interesting topics.

### **Streaming vs. Batching**
The high-level architecture is a stream processing system.
Comparison of three types of systems:
|                         | Services (Online system)      | Batch system (offline system)                          | Streaming system (near real-time system)     |
|-------------------------|-------------------------------|--------------------------------------------------------|----------------------------------------------|
| Responsiveness          | Respond to the client quickly | No response to the client needed                       | No response to the client needed             |
| Input                   | User requests                 | Bounded input with finite size. A large amount of data | Input has no boundary (infinite streams)     |
| Output                  | Responses to clients          | Materialized views, aggregated metrics, etc.           | Materialized views, aggregated metrics, etc. |
| Performance measurement | Availability, latency         | Throughput                                             | Throughput, latency                          |
| Example                 | Online shopping               | MapReduce                                              | Flink [13]                                   |

Our design mixes batching and streaming.

Streaming processes data as it arrives and produces aggregated results in near real-time.
Batching handles the historical data backup.

A system with both a batch path and a streaming path running side by side is called lambda architecture.
The downside is two processing paths, which means two codebases to maintain.

Kappa is the alternative: batch and stream processing in one path.
The idea is to use a single stream processing engine.

Lambda architecture:

<div style="margin-left:3rem">
    <img src="./images/lambda-architecture.png" alt="lambda-architecture" width="500" />
</div>

Kappa architecture:

<div style="margin-left:3rem">
    <img src="./images/kappa-architecture.png" alt="kappa-architecture" width="500" />
</div>

Our high-level design is Kappa, since reprocessing historical data also goes through the aggregation service.

If we have to recalculate aggregated data, eg because of a major bug in the aggregation logic, we recalculate from the stored raw data.
 - The recalculation service retrieves data from raw storage. This is a batch job.
 - The retrieved data goes to a dedicated aggregation service, so the real-time aggregation service isn't affected.
 - Aggregated results go to the second message queue, and then we update the results in the aggregation database.

<div style="margin-left:3rem">
    <img src="./images/recalculation-example.png" alt="recalculation-example" width="500" />
</div>

### **Time**
Aggregation needs a timestamp. It can come from two places:
 - event time - when the ad click happens
 - Processing time - system time of the server that processes the event

With async processing (message queues) and network delays, event time and processing time can differ a lot.
 - With processing time, aggregation results can be inaccurate
 - With event time, we have to deal with delayed events

No perfect answer here, it's a trade-off:
|                 | Pros                                  | Cons                                                                                 |
|-----------------|---------------------------------------|--------------------------------------------------------------------------------------|
| Event time      | Aggregation results are more accurate | Clients might have the wrong time or timestamp might be generated by malicious users |
| Processing time | Server timestamp is more reliable     | The timestamp is not accurate if event is late                                       |

Accuracy matters most, so we use event time for aggregation.

For delayed events, a technique called "watermark" helps.

In the example below, event 2 misses the window where it should be aggregated:

<div style="margin-left:3rem">
    <img src="./images/watermark-technique.png" alt="watermark-technique" width="500" />
</div>

If we deliberately extend the aggregation window, fewer events get missed.
The extended part of the window is the "watermark":

<div style="margin-left:3rem">
    <img src="./images/watermark-2.png" alt="watermark-2" width="500" />
</div>

 - Short watermark: more missed events, lower latency
 - Longer watermark: fewer missed events, higher latency

Some events will be missed whatever the watermark size. Optimizing for such low-probability events isn't worth it.

Instead we fix those inconsistencies with end-of-day reconciliation.

### **Aggregation window**
There are four types of window functions:
 - Tumbling (fixed) window
 - Hopping window
 - Sliding window
 - Session window

We use a tumbling window for ad click aggregation:

<div style="margin-left:3rem">
    <img src="./images/tumbling-window.png" alt="tumbling-window" width="500" />
</div>

And a sliding window for the top N clicked ads in M minutes aggregation:

<div style="margin-left:3rem">
    <img src="./images/sliding-window.png" alt="sliding-window" width="500" />
</div>

### **Delivery guarantees**
The aggregated data is used for billing, so accuracy comes first.

Two questions:
 - How to avoid processing duplicate events
 - How to make sure all events are processed

The delivery guarantees are at-most-once, at-least-once and exactly-once.

At-least-once is usually enough when a small number of duplicates is acceptable.
That isn't the case here: a difference of a small percent can mean millions of dollars.
So we need exactly-once delivery semantics.

### **Data deduplication**
Duplicated data is one of the most common data quality issues.

It comes from several sources:
 - Client-side - a client might resend the same event multiple times. Duplicated events sent with malicious intent are best handled by a risk engine.
 - Server outage - An aggregation service node goes down in the middle of aggregation and the upstream service hasn't received an acknowledgment so event is resent.

Example of duplication caused by a failed acknowledgment on the last hop:

<div style="margin-left:3rem">
    <img src="./images/data-duplication-example.png" alt="data-duplication-example" width="500" />
</div>

Here offset 100 gets processed and sent downstream multiple times.

One way to mitigate it is to store the last seen offset in HDFS/S3, but then the result might never reach downstream:

<div style="margin-left:3rem">
    <img src="./images/data-duplication-example-2.png" alt="data-duplication-example-2" width="500" />
</div>

The last option is to store the offset and interact with downstream atomically. That needs a distributed transaction:

<div style="margin-left:3rem">
    <img src="./images/data-duplication-example-3.png" alt="data-duplication-example-3" width="500" />
</div>

**Personal side-note**: if the downstream system handles the aggregation result idempotently, no distributed transaction is needed.

### **Scale the system**
How the system scales as it grows.

There are three independent components: message queue, aggregation service and database.
They're decoupled, so each scales on its own.

Scaling the message queue:
 - There's no limit on producers, so they scale easily
 - Consumers scale by assigning them to consumer groups and adding more consumers.
 - For that to work, enough partitions must be created up front
 - Consumer rebalancing can take a while with thousands of consumers, so do it off-peak
 - We could also partition the topic by geography, eg `topic_na`, `topic_eu`, etc.

<div style="margin-left:3rem">
    <img src="./images/scale-consumers.png" alt="scale-consumers" width="500" />
</div>

Scaling the aggregation service:

<div style="margin-left:3rem">
    <img src="./images/aggregation-service-scaling.png" alt="aggregation-service-scaling" width="500" />
</div>

 - Map-reduce nodes scale by adding more nodes
 - Aggregation service throughput can be scaled with multi-threading
 - Or we can use resource providers such as Apache YARN to get multi-processing
 - Option 1 is easier, but option 2 is more widely used in practice because it scales better
 - Multi-threading example:

<div style="margin-left:3rem">
    <img src="./images/multi-threading-example.png" alt="multi-threading-example" width="500" />
</div>

Scaling the database:
 - Cassandra supports horizontal scaling natively, using consistent hashing
 - When a node is added to the cluster, data is rebalanced across all (virtual) nodes automatically
 - So no manual (re)sharding is needed

<div style="margin-left:3rem">
    <img src="./images/cassandra-scalability.png" alt="cassandra-scalability" width="500" />
</div>

Another scalability issue is the hotspot: what if one ad is more popular and gets more attention than others?

<div style="margin-left:3rem">
    <img src="./images/hotspot-issue.png" alt="hotspot-issue" width="500" />
</div>

 - In the example above, aggregation service nodes can request extra resources from the resource manager
 - The resource manager allocates more resources, so the original node isn't overloaded
 - The original node splits the events into 3 groups and each of the aggregation nodes handles 100 events
 - The result is written back to the original aggregation node

More sophisticated ways to handle hotspots:
 - Global-Local Aggregation
 - Split Distinct Aggregation

### **Fault Tolerance**
Aggregation nodes process data in memory. If a node goes down, the processed data is lost.

Kafka consumer offsets let another node pick up where the failed one left off.
But there's extra intermediate state to keep, since we're aggregating the top N ads in M minutes.

We can snapshot the ongoing aggregation at a given minute:

<div style="margin-left:3rem">
    <img src="./images/fault-tolerance-example.png" alt="fault-tolerance-example" width="500" />
</div>

If a node goes down, the new node reads the latest committed consumer offset and the latest snapshot, and continues the job:

<div style="margin-left:3rem">
    <img src="./images/fault-tolerance-recovery-example.png" alt="fault-tolerance-recovery-example" width="500" />
</div>

### **Data monitoring and correctness**
The aggregated data is used for billing, so monitoring has to be thorough to keep it correct.

Metrics worth monitoring:
 - **Latency**: Timestamps of different events can be tracked to understand the e2e latency of the system
 - **Message queue size**: If queue size suddenly grows, we need more aggregation nodes. Kafka is a distributed commit log, so we track records-lag metrics instead.
 - **System resources on aggregation nodes**: CPU, disk, JVM, etc.

We also need a reconciliation flow, a batch job that runs at the end of the day.
It calculates the aggregated results from the raw data and compares them with what's stored in the aggregation database:

<div style="margin-left:3rem">
    <img src="./images/reconciliation-flow.png" alt="reconciliation-flow" width="500" />
</div>

### **Alternative design**
In a generalist system design interview you aren't expected to know the internals of specialized big data software.

Explaining your thought process and trade-offs matters more than knowing specific tools, which is why the chapter covers a generic solution.

An alternative that uses off-the-shelf tools: store ad click data in Hive, with an ElasticSearch layer on top for faster queries.

Aggregation is typically done in OLAP databases such as ClickHouse or Druid.

<div style="margin-left:3rem">
    <img src="./images/alternative-design.png" alt="alternative-design" width="500" />
</div>

---

## Step 4: Wrap up
Covered:
 - Data model and API Design
 - Using MapReduce to aggregate ad click events
 - Scaling the message queue, aggregation service and database
 - Mitigating the hotspot issue
 - Monitoring the system continuously
 - Using reconciliation to ensure correctness
 - Fault tolerance

Ad click event aggregation is a typical big data processing system.

Prior knowledge of related technologies makes it easier to understand and design:
 - Apache Kafka
 - Apache Spark
 - Apache Flink
