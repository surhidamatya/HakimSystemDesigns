# Chapter 17: Nearby Friends

## Introduction

Backend for an app where users share their location and see which friends are **nearby**.

The big difference from the proximity chapter: here **locations constantly change**. There, business addresses mostly stay put.

---

## Step 1: Understand the Problem and Establish Design Scope

Some questions to drive the interview:
 * C: How geographically close is considered to be "nearby"?
 * I: 5 miles, this number should be configurable
 * C: Is distance calculated as straight-line distance vs. taking into consideration eg a river in-between friends
 * I: Yes, that is a reasonable assumption
 * C: How many users does the app have?
 * I: 1bil users and 10% of them use the nearby friends feature
 * C: Do we need to store location history?
 * I: Yes, it can be valuable for eg machine learning
 * C: Can we assume inactive friends will disappear from the feature in 10min
 * I: Yes
 * C: Do we need to worry about GDPR, etc?
 * I: No, for simplicity's sake

### **Functional requirements**

 * Users see nearby friends on their mobile app. Each friend has a distance and a timestamp showing when the location was updated.
 * The nearby friends list updates every few seconds.

### **Non-functional requirements**

- **Low latency**: location updates should arrive without much delay
- **Reliability**: losing an occasional data point is fine, but the system should be generally available
- **Eventual consistency**: the location data store doesn't need strong consistency. A few seconds of delay between replicas is acceptable

### **Back-of-the-envelope**

Estimates for scale:
 * Nearby friends are friends within a 5 mile radius
 * Location refresh interval is 30s. People walk slowly, so there's no need to update more often.
 * On average, 100mil users use the feature every day, with 10% concurrent users, ie 10mil
 * On average, a user has 400 friends, all of them use the nearby friends feature
 * App displays 20 nearby friends per page
 * **Location Update QPS** = 10mil / 30 == ~334k updates per second

---

## Step 2: Propose High-Level Design and Get Buy-In

Before API and data model design, we look at the communication protocol first. It's less common than plain request-response.

### **High-level design**

At a high level we need message passing between peers. That could be done peer-to-peer, but it's not practical for a mobile app with a flaky connection and tight power limits.

More practical: a shared backend that fans out to the friends you want to reach:

<div style="margin-left:3rem">
    <img src="./images/fan-out-backend.png" alt="fan-out-backend" width="500" />
</div>

What the backend does:
 * Receives location updates from all active users
 * For each update, finds all active users who should receive it and forwards it to them
 * Doesn't forward location data if the distance between friends is beyond the configured threshold

Sounds simple. The hard part is the scale.

We start with a simpler design and cover a more advanced approach in the deep dive:

<div style="margin-left:3rem">
    <img src="./images/simple-high-level-design.png" alt="simple-high-level-design" width="500" />
</div>

- **Load balancer**: spreads traffic across the rest API servers and the bidirectional web socket servers
- **Rest API servers**: handle auxiliary tasks such as managing friends, updating profiles, etc
- **Websocket servers**: stateful servers that forward location updates to the right clients. They also seed the mobile client with nearby friends' locations at initialization (covered later).
- **Redis location cache**: stores the most recent location of each active user. Each entry has a TTL. When the TTL expires, the user is no longer active and the entry is removed from the cache.
- **User database**: stores user and friendship data. Relational or NoSQL both work.
- **Location history database**: stores the history of user locations. The nearby friends feature doesn't use it directly. It's there for analytics.
- **Redis pubsub**: a lightweight message bus with a separate topic (channel) for each user's location updates.

<div style="margin-left:3rem">
    <img src="./images/redis-pubsub-usage.png" alt="redis-pubsub-usage" width="500" />
</div>

In the example above, websocket servers subscribe to the channels of the users connected to them and forward location updates to the right users as they arrive.

### **Periodic location update**

How the periodic location update flow works:

<div style="margin-left:3rem">
    <img src="./images/periodic-location-update.png" alt="periodic-location-update" width="500" />
</div>

 * Mobile client sends a location update to the load balancer
 * Load balancer forwards it to the websocket server's persistent connection for that client
 * Websocket server saves the location to the location history database
 * Location is updated in the location cache. The websocket server also keeps it in memory for later distance calculations for that user
 * Websocket server publishes the location to the user's channel via redis pub sub
 * Redis pubsub broadcasts the update to all subscribers of that channel, ie the servers responsible for the user's friends
 * Subscribed web socket servers receive the update, work out which users it should go to, and send it

A more detailed version of the same flow:

<div style="margin-left:3rem">
    <img src="./images/detailed-periodic-location-update.png" alt="detailed-periodic-location-update" width="500" />
</div>

On average there are 40 location updates to forward: a user has 400 friends and 10% of them are online at a time.

### **API Design**

Websocket routines we need to support:
 * periodic location update - user sends location data to websocket server
 * client receives location update - server sends friend location data and timestamp
 * websocket client initialization - client sends user location, server sends back nearby friends location data
 * Subscribe to a new friend - websocket server sends a friend ID the mobile client should track, eg when a friend appears online for the first time
 * Unsubscribe a friend - websocket server sends a friend ID the mobile client should unsubscribe from, eg when the friend goes offline

HTTP API - normal request/response payloads for the auxiliary work.

### **Data model**

 * The location cache stores a mapping between `user_id` and `lat,long,timestamp`. Redis fits well: we only care about the current location, and it supports the TTL eviction we need.
 * The location history table stores the same data in a relational table with four columns: `user_id`, `lat`, `long` and `timestamp`. Cassandra can be used here since it's optimized for write-heavy loads.

---

## Step 3: Design Deep Dive

How to scale the high-level design to the target scale.

### **How well does each component scale?**

- **API servers**: scale easily with autoscaling groups and more server instances
- **Websocket servers**: easy to scale out, but existing connections need to be shut down gracefully when a server is torn down. Eg mark the server as "draining" in the load balancer and stop sending it new connections before finally removing it from the pool
- **Client initialization**: when a client first connects to a server, the server fetches the user's friends, subscribes to their channels on redis pubsub, fetches their locations from the cache and sends them to the client
- **User database**: can be sharded by user_id. It might also make sense to expose user/friends data through a dedicated service and API, managed by a dedicated team
- **Location cache**: easy to shard by adding redis nodes. The TTL also caps the max memory used at any time. The large write load still needs handling
- **Redis pub/sub server**: channels that exist but aren't in use consume no memory. So we can pre-allocate channels for every user of the nearby friends feature, and avoid creating a channel and notifying active websocket servers whenever a user comes online

### **Scaling deep-dive on redis pub/sub component**

About 200gb of memory is needed to hold all pub/sub channels. That's 2 redis servers with 100gb each.

We need to push ~14mil location updates per second. Assuming one server handles ~100k pushes per second, that takes at least 140 redis servers.

So we need a distributed redis cluster to handle the CPU load.

To run a distributed redis cluster we need a service discovery component, such as zookeeper or etcd, to track which servers are alive.

The data we need to encode in service discovery:

<div style="margin-left:3rem">
    <img src="./images/channel-distribution-data.png" alt="channel-distribution-data" width="500" />
</div>

Websocket servers fetch this encoded data from zookeeper to find where a given channel lives. The hash ring data can be cached in memory on each websocket server.

To scale the cluster up or down, a daily job can resize it based on historical traffic. We can also overprovision to absorb spikes.

The redis cluster can be treated as a stateful storage server. Some state is kept for the channels, and subscribers need to be coordinated so they hand off to newly provisioned nodes.

Things to watch out for during scaling operations:
 * Lots of resubscription requests from the web socket servers, since channels get moved around
 * Some location updates might be missed during the operation. That's acceptable here, but we should still minimize it. Do the operation when traffic is at its lowest point of the day.
 * Consistent hashing minimizes the number of channels moved when servers are added or removed

<div style="margin-left:3rem">
    <img src="./images/consistent-hashing.png" alt="consistent-hashing" width="500" />
</div>

### **Adding/removing friends**

When a friend is added or removed, the websocket server responsible for the affected user needs to subscribe to or unsubscribe from that friend's channel.

Nearby friends is part of a larger app, so we can assume a callback on the mobile client can be registered for these events. The client then sends a message to the websocket server to do the right action.

### **Users with many friends**

We can cap the number of friends a user can have. Facebook, for example, caps it at 5000.

The websocket server handling a "whale" user may see a higher load, but with enough web socket servers it should be fine.

### **Nearby random person**

What if the interviewer wants a feature where a random person occasionally pops up on the nearby friends map?

One way: define a pool of pubsub channels based on geohash:

<div style="margin-left:3rem">
    <img src="./images/geohash-pubsub.png" alt="geohash-pubsub" width="500" />
</div>

Anyone within a geohash subscribes to its channel to receive location updates for random users:

<div style="margin-left:3rem">
    <img src="./images/location-updates-geohash.png" alt="location-updates-geohash" width="500" />
</div>

We could also subscribe to several geohashes to cover someone who is close but in a bordering geohash:

<div style="margin-left:3rem">
    <img src="./images/geohash-borders.png" alt="geohash-borders" width="500" />
</div>

### **Alternative to Redis pub/sub**

An alternative to Redis for pub/sub is Erlang, a general programming language built for distributed applications.

With it we can spawn millions of small Erlang processes that talk to each other. Both the websocket connections and the pub/sub channels can live inside one distributed Erlang application.

The catch: Erlang is niche, and it can be hard to find strong Erlang developers.

---

## Step 4: Wrap Up

Core components:
- **Web socket servers**: real-time communication between client and server
- **Redis**: fast reads and writes of location data, plus pub/sub channels

Also covered: scaling the rest api servers, websocket servers, data layer and redis pub/sub servers, an alternative to Redis pub/sub, and a "random nearby person" feature.
