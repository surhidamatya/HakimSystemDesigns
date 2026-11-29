# Chapter 5: Design Consistent Hashing

## Introduction
Consistent hashing distributes requests and data across servers so you can scale horizontally. It limits how much data moves when servers are added or removed, and it spreads data evenly to avoid hotspots.

## The Rehashing Problem
### Explanation
With a traditional hash such as `serverIndex = hash(key) % N`, changing the number of servers causes trouble. For example:
- Removing a server reassigns most keys, which causes cache misses.
- Adding a server also moves keys that didn't need to move.

  <img src="./images/server-hashing.png"  alt="Server hashing" width="450">

- This works fine while the server pool size is fixed. Problems start when servers are added or removed.

  <img src="./images/server-hashing-miss.png"  alt="Server hashing Miss" width="450">

### The Issue
Most keys get redistributed when the server count changes, which is inefficient and causes overload.

## Consistent Hashing
### Definition
Consistent hashing remaps only a fraction of keys when servers are added or removed.

### Concepts
1. **Hash Space and Ring:** The hash space is a ring, with hash values from `0` to `2^160-1` (e.g., using a hash function like SHA-1). Connecting both ends gives the ring.
    <p align="center">
    <img src="./images/hash-ring.png"  alt="Hash Ring" width="450">
    </p>

- Using the same hash function f, servers are mapped onto the ring by server IP or name.  

    <p align="center">
    <img src="./images/server-ring.png"  alt="Server Ring" width="450">
    </p>

1. **Server Lookup**
- To find a key's server, go clockwise on the ring from the key's position until you hit a server.

  <p align="center">
  <img src="./images/server-lookup.png"  alt="Server Lookup" width="450">
  </p>

2. **Adding and Removing Servers**
- Adding a server moves only nearby keys. A fraction of keys go to the new server.
  
  <p align="center">
  <img src="./images/adding-server.png"  alt="Adding Server" width="450">
  </p>

- Removing a server affects only the keys in its range. Those keys go to the next server clockwise.

  <p align="center">
  <img src="./images/removing-server.png"  alt="Removing Server" width="450">
  </p>

## Challenges and Solutions
### Two Issues in the Basic Approach
1. **Uneven Partition Sizes:** Servers can end up with unequal partitions.
2. **Non-uniform Key Distribution:** Some servers can get far more keys than others.

### Solution: Virtual Nodes
- Each server is represented by multiple virtual nodes, spread uniformly around the ring.
- Virtual nodes balance the key distribution. The more virtual nodes there are, the more balanced it gets, because the standard deviation shrinks.
   
  <p align="center">
  <img src="./images/virtual-nodes.png"   alt="Virtual Nodes" width="450">
  </p>

## Affected Keys
When servers are added or removed:
- **Added Server:** The affected keys are those between the new server and its predecessor.
  In the example below, server 4 is added to the ring. The affected range starts at s4 (the new
  node) and goes anticlockwise until it finds a server (s3). So the keys
  between s3 and s4 need to move to s4.

  <p align="center">
  <img src="./images/server-addition.png"   alt="Server Addition" width="450">
  </p>

- **Removed Server:** The affected keys are those between the removed server and its predecessor. In the example below, when server s1 is removed, the affected range starts at s1
(the removed node) and goes anticlockwise until it finds a server (s0). So the keys between s0 and s1 must move to s2.
   
  <p align="center">
  <img src="./images/server-removed.png"   alt="Server Removed" width="450">
  </p>

## Benefits of Consistent Hashing
- **Minimized Redistribution:** Only a fraction of keys are reassigned.
- **Scalability:** Horizontal scaling works.
- **Mitigates Hotspots:** Data is balanced, so no server gets overloaded.

## Real-World Applications
- Amazon Dynamo DB
- Apache Cassandra
- Discord
- Akamai CDN
- Maglev Load Balancer
