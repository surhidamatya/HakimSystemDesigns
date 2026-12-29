# Chapter 19: Distributed Message Queue

## Introduction

This chapter designs a **distributed message queue**.

Why use a message queue:
- **Decoupling**: no tight coupling between components, so each can be updated separately.
- **Scalability**: producers and consumers scale independently based on traffic.
- **Availability**: if one part of the system goes down, the other parts keep talking to the queue.
- **Performance**: producers write messages without waiting for consumers to confirm.

Popular implementations: Kafka, RabbitMQ, RocketMQ, Apache Pulsar, ActiveMQ, ZeroMQ.

Strictly speaking, Kafka and Pulsar are not message queues. They are event streaming platforms.
The features of the two kinds have converged enough that the line between them is blurry.

Here we build a message queue with some more advanced features: long data retention, repeated message consumption, etc.

---

## Step 1: Understand the Problem and Establish Design Scope

A message queue has a simple basic job: producers produce messages and consumers consume them.
The harder questions are performance, message delivery, data retention, etc.

Sample questions between Candidate and Interviewer:
 * C: What's the format and average message size? Is it text only?
 * I: Text only, usually a few KBs.
 * C: Can messages be consumed repeatedly?
 * I: Yes, different consumers can consume the same messages repeatedly. This is an added requirement. Traditional message queues don't support it.
 * C: Are messages consumed in the same order they were produced?
 * I: Yes, the order guarantee should be preserved. Also an added requirement, traditional message queues don't support it.
 * C: What are the data retention requirements?
 * I: Messages are retained for two weeks. Added requirement as well.
 * C: How many producers and consumers do we want to support?
 * I: The more, the better.
 * C: What data delivery semantic do we want to support? At-most-once, at-least-once, exactly-once?
 * I: At-least-once for sure. Ideally all of them, configurable.
 * C: What's the target throughput and end-to-end latency?
 * I: High throughput for use cases like log aggregation, low latency for more traditional use cases.

### **Functional requirements**

 * Producers send messages to a message queue
 * Consumers consume messages from the queue
 * Messages can be consumed once or repeatedly
 * Historical data can be truncated
 * Message size is in the KB range
 * Order of messages needs to be preserved
 * Data delivery semantics are configurable: at-most-once/at-least-once/exactly-once.

### **Non-functional requirements**

- **High throughput or low latency**: configurable based on use case
- **Scalable**: the system is distributed and handles a sudden surge in message volume
- **Persistent and durable**: data is persisted on disk and replicated among nodes

Traditional message queues usually don't retain data and don't guarantee ordering. That simplifies the design a lot, and we'll cover it below.

---

## Step 2: Propose High-Level Design and Get Buy-In

Main components of a message queue:

<div style="margin-left:3rem">
    <img src="./images/message-queue-components.png" alt="message-queue-components" width="500" />
</div>

 * Producer sends messages to a queue
 * Consumer subscribes to a queue and consumes the messages it subscribed to
 * The message queue is a service in the middle. It decouples producers from consumers so they scale independently.
 * Producer and consumer are both clients, the message queue is the server.

### **Messaging models**

The first model is point-to-point, common in traditional message queues:

<div style="margin-left:3rem">
    <img src="./images/point-to-point-model.png" alt="point-to-point-model" width="500" />
</div>

 * A message is sent to a queue and consumed by exactly one consumer.
 * There can be many consumers, but each message is consumed only once.
 * Once a message is acknowledged as consumed, it is removed from the queue.
 * Point-to-point has no data retention. Our design does.

The publish-subscribe model is more common for event streaming platforms:

<div style="margin-left:3rem">
    <img src="./images/publish-subscribe-model.png" alt="publish-subscribe-model" width="500" />
</div>

 * Messages belong to a topic.
 * Consumers subscribe to a topic and receive all messages sent to it.

### **Topics, partitions and brokers**

What if the data volume for a topic is too large? One way to scale is to split the topic into partitions (aka sharding):

<div style="margin-left:3rem">
    <img src="./images/partitions.png" alt="partitions" width="500" />
</div>

 * Messages sent to a topic are evenly distributed across partitions
 * The servers that host partitions are called brokers
 * Each partition works like a queue with FIFO processing. Message order is preserved within a partition.
 * The position of a message within the partition is called an **offset**.
 * Each produced message goes to one specific partition. A partition key says which partition a message should land in.
   * Eg a `user_id` can be the partition key to guarantee ordering of messages for the same user.
 * Each consumer subscribes to one or more partitions. When several consumers consume the same messages, they form a consumer group.

### **Consumer groups**

A consumer group is a set of consumers working together to consume messages from a topic:

<div style="margin-left:3rem">
    <img src="./images/consumer-groups.png" alt="consumer-groups" width="500" />
</div>

 * Messages are replicated per consumer group (not per consumer).
 * Each consumer group keeps its own offset.
 * Reading in parallel within a group improves throughput but hurts the ordering guarantee.
 * Fix: allow only one consumer from a group to subscribe to a given partition.
 * So a group can't have more consumers than there are partitions.

### **High-level architecture**

<div style="margin-left:3rem">
    <img src="./images/high-level-architecture.png" alt="high-level-architecture" width="500" />
</div>

- **Clients**: producer and consumer. The producer pushes messages to a designated topic. The consumer group subscribes to messages from a topic.
- **Brokers**: hold multiple partitions. A partition holds a subset of the messages for a topic.
- **Data storage**: stores messages in partitions.
- **State storage**: keeps consumer states.
- **Metadata storage**: stores configuration and topic properties.
- **Coordination service**: service discovery (which brokers are alive) and leader election (which broker is the leader, responsible for assigning partitions).

---

## Step 3: Design Deep Dive

To get high throughput and still meet the long retention requirement, the design makes these choices:
 * An on-disk data structure that fits the properties of modern HDDs and the disk caching strategies of modern operating systems.
 * An immutable message data structure, which avoids extra copying. Copying is expensive in a high volume/high traffic system.
 * Writes designed around batching, since small I/O is an enemy of high throughput.

### **Data storage**

To pick a data store for messages, look at the properties of the workload:
 * Write-heavy and read-heavy
 * No update/delete operations. (Traditional message queues do have a "delete" since messages aren't retained.)
 * Mostly sequential read/write access.

Options:
- **Database**: not ideal. Typical databases don't handle write-heavy and read-heavy loads well at the same time.
- **Write-ahead log (WAL)**: a plain file that only supports appending, and is very HDD-friendly.
  * Partitions are split into segments so we don't maintain one huge file.
  * Old segments are read-only. Only the latest segment accepts writes.

<div style="margin-left:3rem">
    <img src="./images/wal-example.png" alt="wal-example" width="500" />
</div>

WAL files are very efficient on traditional HDDs.

People think HDD access is slow, but that depends a lot on the access pattern.
With sequential access (our case), HDDs can reach several hundred MB/s of write/read speed, which is enough for our needs.
We also rely on the OS caching disk data in memory aggressively.

### **Message data structure**

The message schema has to be the same across producer, queue and consumer to avoid extra copying. That makes processing much more efficient.

Example message structure:

<div style="margin-left:3rem">
    <img src="./images/message-structure.png" alt="message-structure" width="500" />
</div>

The message key decides which partition a message belongs to. An example mapping is `hash(key) % numPartitions`.
For more flexibility, the producer can override the default keys to control which partitions messages go to.

The message value is the payload. It can be plaintext or a compressed binary block.

**Note:** unlike in a KV store, message keys don't have to be unique. Duplicate keys are fine, and the key can be missing.

Other message fields:
- **Topic**: the topic the message belongs to
- **Partition**: the ID of the partition the message belongs to
- **Offset**: the position of the message in a partition. A message can be located via `topic`, `partition`, `offset`.
- **Timestamp**: when the message is stored
- **Size**: the size of the message
- **CRC**: checksum to check message integrity

Extra features such as filtering can be supported by adding more fields.

### **Batching**

Batching matters a lot for performance. It's used in the producer, the consumer and the message queue.

Why:
 * It lets the OS group messages together, which spreads the cost of expensive network round trips over many messages
 * Messages are written to the WAL in groups, sequentially, which gives lots of sequential writes and good disk caching.

Trade-off between latency and throughput:
 * More batching: higher throughput, higher latency.
 * Less batching: lower throughput, lower latency.

If the system is deployed as a traditional message queue and needs lower latency, tune it to a smaller batch size.

If tuned for throughput, we may need more partitions per topic to make up for the slower sequential disk write throughput.

### **Producer flow**

If a producer wants to send a message to a partition, which broker should it connect to?

One option is a routing layer that routes messages to the correct broker. With replication enabled, the correct broker is the leader replica:

<div style="margin-left:3rem">
    <img src="./images/routing-layer.png" alt="routing-layer" width="500" />
</div>

 * The routing layer reads the replication plan from the metadata store and caches it locally.
 * The producer sends a message to the routing layer.
 * The message is forwarded to broker 1, the leader of that partition.
 * Follower replicas pull the new message from the leader. Once enough confirmations arrive, the leader commits the data and responds to the producer.

Replicas are there for fault tolerance.

This works but has drawbacks:
 * Extra network hops because of the extra component
 * The design doesn't allow batching messages

To fix these, embed the routing layer into the producer:

<div style="margin-left:3rem">
    <img src="./images/routing-layer-producer.png" alt="routing-layer-producer" width="500" />
</div>

 * Fewer network hops, so lower latency
 * Producers control which partition a message is routed to
 * The buffer lets us batch messages in memory and send bigger batches in a single request, which raises throughput.

Picking the batch size is the classic throughput vs latency trade-off.

<div style="margin-left:3rem">
    <img src="./images/batch-size-throughput-vs-latency.png" alt="batch-size-throughput-vs-latency" width="500" />
</div>

 * A larger batch means a longer wait before the batch is committed.
 * A smaller batch is sent sooner, so latency is lower, but so is throughput.

### **Consumer flow**

The consumer gives its offset in a partition and receives a chunk of messages starting from that offset:

<div style="margin-left:3rem">
    <img src="./images/consumer-example.png" alt="consumer-example" width="500" />
</div>

First decision: push or pull.
- **Push model**: lower latency, since the broker pushes messages to the consumer as it receives them.
  * But if consumption falls behind production, the consumer can be overwhelmed.
  * Consumers with different processing power are hard to handle because the broker controls the rate of consumption.
- **Pull model**: the consumer controls the consumption rate.
  * If consumption is slow, the consumer isn't overwhelmed and we can scale it to catch up.
  * Pull suits batch processing better. With push, the broker can't know how many messages a consumer can handle.
  * With pull, consumers can fetch large batches aggressively.
  * Downside: higher latency, and extra network calls when there are no new messages. The second problem can be reduced with long polling.

So most message queues (and this design) pick pull.

<div style="margin-left:3rem">
    <img src="./images/consumer-flow.png" alt="consumer-flow" width="500" />
</div>

 * A new consumer subscribes to topic A and joins group 1.
 * The right broker node is found by hashing the group name. That way all consumers in a group connect to the same broker.
 * This consumer group coordinator is not the same thing as the coordination service (ZooKeeper).
 * The coordinator confirms the consumer joined the group and assigns partition 2 to it.
 * There are different partition assignment strategies: round-robin, range, etc.
 * The consumer fetches the latest messages from the last offset. The state storage keeps the consumer offsets.
 * The consumer processes the messages and commits the offset to the broker. The order of those two operations affects the delivery semantics.

### **Consumer rebalancing**

Rebalancing decides which consumer is responsible for which partition.

It happens when a consumer joins/leaves or a partition is added/removed.

The broker acting as coordinator does most of the work of orchestrating a rebalance.

<div style="margin-left:3rem">
    <img src="./images/consumer-rebalancing.png" alt="consumer-rebalancing" width="500" />
</div>

 * All consumers in the same group connect to the same coordinator. The coordinator is found by hashing the group name.
 * When the consumer list changes, the coordinator picks a new leader for the group.
 * The group leader calculates a new partition dispatch plan and reports it to the coordinator, which broadcasts it to the other consumers.

When the coordinator stops receiving heartbeats from the consumers in a group, a rebalance is triggered:

<div style="margin-left:3rem">
    <img src="./images/consumer-rebalance-example.png" alt="consumer-rebalance-example" width="500" />
</div>

What happens when a consumer joins a group:

<div style="margin-left:3rem">
    <img src="./images/consumer-join-group-usecase.png" alt="consumer-join-group-usecase" width="500" />
</div>

 * At first only consumer A is in the group and it consumes all partitions.
 * Consumer B sends a request to join the group.
 * The coordinator tells all group members it's time to rebalance. This is passive: it comes as a response to the heartbeat.
 * Once all consumers have rejoined, the coordinator picks a leader and tells the rest about the election result.
 * The leader generates the partition dispatch plan and sends it to the coordinator. The others wait for the plan.
 * Consumers start consuming from their newly assigned partitions.

What happens when a consumer leaves the group:

<div style="margin-left:3rem">
    <img src="./images/consumer-leaves-group-usecase.png" alt="consumer-leaves-group-usecase" width="500" />
</div>

 * Consumers A and B are in the same group
 * Consumer B asks to leave the group
 * When the coordinator receives A's heartbeat, it tells A it's time to rebalance.
 * The remaining steps are the same.

It's similar when a consumer doesn't send a heartbeat for a long time:

<div style="margin-left:3rem">
    <img src="./images/consumer-no-heartbeat-usecase.png" alt="consumer-no-heartbeat-usecase" width="500" />
</div>

### **State storage**

State storage holds the mapping between partitions and consumers, and the last consumed offset for each partition.

<div style="margin-left:3rem">
    <img src="./images/state-storage.png" alt="state-storage" width="500" />
</div>

Group 1's offset is at 6, so all earlier messages are consumed. If a consumer crashes, the new consumer continues from that message onwards.

Access patterns for consumer state:
 * Frequent reads/writes, but low volume
 * Updated often, rarely deleted
 * Random reads/writes
 * Data consistency matters

Given that, a fast KV store like ZooKeeper fits.

### **Metadata storage**

Metadata storage holds configuration and topic properties: partition number, retention period, replica distribution.

Metadata changes rarely and the volume is small, but consistency requirements are high.
ZooKeeper is a good fit here too.

### **ZooKeeper**

ZooKeeper is needed to build a distributed message queue.

It's a hierarchical key-value store, commonly used as a distributed configuration and synchronization service and as a naming registry (ie service discovery).

<div style="margin-left:3rem">
    <img src="./images/zookeeper.png" alt="zookeeper" width="500" />
</div>

With this change, the broker only keeps the message data. Metadata and state storage live in ZooKeeper.

ZooKeeper also helps with leader election among the broker replicas.

### **Replication**

Hardware failures in a distributed system are certain to happen. Replication gives us high availability.

<div style="margin-left:3rem">
    <img src="./images/replication-example.png" alt="replication-example" width="500" />
</div>

 * Each partition is replicated across multiple brokers, with only one leader replica.
 * Producers send messages to leader replicas
 * Followers pull the replicated messages from the leader
 * Once enough replicas are in sync, the leader acknowledges to the producer
 * The distribution of replicas for each partition is the replica distribution plan.
 * The leader for a partition creates the replica distribution plan and saves it in ZooKeeper

### **In-sync replicas**

Problem: keeping messages in sync between the leader and its followers for a partition.

In-sync replicas (ISR) are the replicas of a partition that stay in sync with the leader.

`replica.lag.max.messages` sets how many messages a replica can lag behind the leader and still count as in-sync.

<div style="margin-left:3rem">
    <img src="./images/in-sync-replicas-example.png" alt="in-sync-replicas-example" width="500" />
</div>

 * Committed offset is 13
 * Two new messages are written to the leader but not committed yet.
 * A message is committed once all replicas in the ISR have synced it
 * Replicas 2 and 3 fully caught up with the leader, so they are in the ISR
 * Replica 4 lagged behind, so it's removed from the ISR for now

ISR is a trade-off between performance and durability.
 * For producers not to lose messages, all replicas should be in sync before an acknowledgment is sent
 * But one slow replica makes the whole partition unavailable

Acknowledgment handling is configurable.

`ACK=all`: all replicas in the ISR have to sync a message. Sending is slow, durability is highest.

<div style="margin-left:3rem">
    <img src="./images/ack-all.png" alt="ack-all" width="500" />
</div>

`ACK=1`: the producer gets an acknowledgment once the leader receives the message. Sending is fast, durability is low.

<div style="margin-left:3rem">
    <img src="./images/ack-1.png" alt="ack-1" width="500" />
</div>

`ACK=0`: the producer sends messages without waiting for any acknowledgment from the leader. Sending is fastest, durability is lowest.

<div style="margin-left:3rem">
    <img src="./images/ack-0.png" alt="ack-0" width="500" />
</div>

On the consumer side, we can connect all consumers to the leader of a partition and let them read from it:
 * Simplest design, easiest to operate
 * A message in a partition goes to only one consumer in a group, which limits the connections to the leader replica
 * Connections to the leader replica are usually few unless the topic is very hot
 * A hot topic can be scaled by adding partitions and consumers
 * Sometimes it makes sense to let a consumer read from an ISR instead, eg if it's in a separate DC

The leader maintains the ISR list. It tracks the lag between itself and each replica.

### **Scalability**

How to scale each part of the system.

#### Producer

The producer is much simpler than the consumer. Scaling it is just adding or removing producer instances.

#### Consumer

Consumer groups are isolated from each other, so adding or removing a group is easy.

Rebalancing handles consumers being added to or removed from a group.

Consumer group rebalancing gives us scalability and fault tolerance.

#### Broker

How do brokers handle failure?

<div style="margin-left:3rem">
    <img src="./images/broker-failure-recovery.png" alt="broker-failure-recovery" width="500" />
</div>

 * When a broker fails, there are still enough replicas to avoid losing partition data
 * A new leader is elected and the broker coordinator redistributes the partitions that were on the failed broker to existing replicas
 * Existing replicas pick up the new partitions and act as followers until they catch up with the leader and join the ISR

More things to consider for broker fault tolerance:
 * The minimum number of ISRs balances latency and safety. Tune it to your needs.
 * If all replicas of a partition are on the same node, that's a waste. Replicas should be spread across different brokers.
 * If all replicas of a partition crash, the data is lost forever. Spreading replicas across data centers helps, but adds a lot of latency. One workaround is [data mirroring](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=27846330).

How do we redistribute replicas when a new broker is added?

<div style="margin-left:3rem">
    <img src="./images/broker-replica-redistribution.png" alt="broker-replica-redistribution" width="500" />
</div>

 * Temporarily allow more replicas than configured, until the new broker catches up
 * Once it does, remove the partition replica that's no longer needed

#### Partition

When a new partition is added, the producer is notified and consumer rebalancing is triggered.

For data storage, we can store only new messages in the new partition instead of copying all the old ones:

<div style="margin-left:3rem">
    <img src="./images/partition-exmaple.png" alt="partition-example" width="500" />
</div>

Decreasing the number of partitions is more involved:

<div style="margin-left:3rem">
    <img src="./images/partition-decrease.png" alt="partition-decrease" width="500" />
</div>

 * Once a partition is decommissioned, new messages go only to the remaining partitions
 * The decommissioned partition isn't removed right away because messages can still be consumed from it
 * Only after a pre-configured retention period passes is the data truncated and the storage space freed
 * During the transition, producers send messages only to active partitions, but consumers read from all
 * Once the retention period expires, consumers are rebalanced

### **Data delivery semantics**

#### At-most once

Messages are delivered no more than once, and might not be delivered at all.

<div style="margin-left:3rem">
    <img src="./images/at-most-once.png" alt="at-most-once" width="500" />
</div>

 * The producer sends a message asynchronously to a topic. If delivery fails, there is no retry.
 * The consumer fetches a message and commits the offset right away. If the consumer crashes before processing the message, it won't be processed.

#### At-least once

A message can be sent more than once, and no message should be left unprocessed.

<div style="margin-left:3rem">
    <img src="./images/at-least-once.png" alt="at-least-once" width="500" />
</div>

 * The producer sends with `ack=1` or `ack=all`. If there's any issue, it keeps retrying.
 * The consumer fetches the message and commits the offset only after it's done processing.
 * A message can be delivered more than once, eg if the consumer crashes after processing but before committing the offset.
 * So this fits use cases where duplicates are acceptable or deduplication is possible.

#### Exactly once

Very costly for the system to implement, though it's the friendliest guarantee for users:

<div style="margin-left:3rem">
    <img src="./images/exactly-once.png" alt="exactly-once" width="500" />
</div>

### **Advanced features**

Some advanced features that might come up in the interview.

#### Message filtering

Some consumers want only messages of a certain type within a partition.

One way is a separate topic for each subset of messages, but that gets costly when there are many different use cases.
 * Storing the same message in different topics wastes resources
 * The producer is tightly coupled to consumers, since it changes with every new consumer requirement

Message filtering solves this.
 * Naive approach: filter on the consumer side. That adds unnecessary consumer traffic.
 * Alternative: attach tags to messages, and consumers say which tags they subscribe to
 * Filtering on message payloads is possible but hard, and unsafe for encrypted/serialized messages
 * For more complex mathematical formulas, the broker could implement a grammar parser or script executor, but that's heavy for a message queue

<div style="margin-left:3rem">
    <img src="./images/message-filtering.png" alt="message-filtering" width="500" />
</div>

#### Delayed messages & scheduled messages

Sometimes we want to delay or schedule delivery.
For example, we submit a payment verification check for 30m from now, which triggers the consumer to see if the payment succeeded.

Send messages to temporary storage in the broker, then move them to the partition at the right time:

<div style="margin-left:3rem">
    <img src="./images/delayed-message-implementation.png" alt="delayed-message-implementation" width="500" />
</div>

 * The temporary storage can be one or more special message topics
 * The timing function can be dedicated delay queues or a [hierarchical time wheel](http://www.cs.columbia.edu/~nahum/w6998/papers/sosp87-timing-wheels.pdf)

---

## Step 4: Wrap Up

More talking points:
- **Protocol of communication**: it has to support all the use cases and high data volume, and verify message integrity. Popular protocols: AMQP and the Kafka protocol.
- **Retry consumption**: if a message can't be processed right away, send it to a dedicated retry topic to be attempted later.
- **Historical data archive**: old messages can be backed up in high-capacity storage such as HDFS or object storage (eg S3).
