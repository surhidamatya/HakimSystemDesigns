# Chapter 12: Design a Chat System

## Introduction
A **chat system** handles real-time messaging between users. This chapter designs a chat app with:
- **One-on-One Chat**
- **Group Chat (max 100 users)**
- **Online Presence Indicators**
- **Multiple Device Support**
- **Push Notifications**

Target is **50 million daily active users (DAU)**, with chat history stored permanently.

---

## Step 1: Understanding the Problem

### Requirements
1. **Features:**
   - One-on-one and group chat (max 100 members).
   - Text messages (up to 100,000 characters).
   - Online/offline indicators.
   - Multiple devices.
   - Push notifications.
2. **Scale:** 50 million DAU.
3. **Storage:** Chat history kept permanently.

---

## Step 2: High-Level Design

### Communication Protocols
1. **Sender Side:** HTTP for sending messages, using persistent connections (keep-alive) to cut overhead.

      <div style="margin-left:2rem">
      <img src="./images/basic-design.png" alt="Basic Design" width="500">    
      </div>

2. **Receiver Side:**
   - **Polling:**
      - The client asks the server every so often whether there are new messages.
      - Wasteful: lots of repeated requests, most of them empty.

         <img src="./images/polling.png" alt="Polling" width="400">    

   - **Long Polling:** 
      - The connection stays open until a message arrives. 
      - Wasteful for inactive users.

         <img src="./images/long-polling.png" alt="Long Polling" width="400">

   - **WebSocket:** 
      - A bi-directional, persistent connection. Chosen for both sending and receiving.
      - Messages are sent and received over the WebSocket (ws) protocol.

         <img src="./images/websocket.png" alt="Websocket"  width="400" >    
   
---

### Components

<div style="margin-left:5rem">
   <img src="./images/high-level-stateless-arch.png" alt="High Level Architecture" height="350">    
   <img src="./images/high-level-statefull-arch.png" alt="High Level Architecture" height="350" width="550">
</div>

1. **Stateless Services:**
   - Signup, login, and user profile management.
   - Connected to service discovery, which recommends the best chat server.
2. **Stateful Services:**
   - Chat servers hold the persistent WebSocket connections.
   - They deliver and sync messages.
3. **Third-Party Integration:**
   - Push notification services tell users about new messages.
   - Notification details are in the Notification System chapter.


---
### Design

The client keeps a persistent WebSocket connection to a chat server for real-time messaging.

<div style="margin-left:3rem">
      <img src="./images/high-level-design.png" alt="High Level Design" width="450"> 
</div>

- Chat servers send and receive messages.
- Presence servers manage online/offline status.
- API servers handle everything else: login, signup, profile changes, etc.
- Notification servers send push notifications.
- A key-value store holds the chat history. Reasons for using one:
   - It scales horizontally with little effort.
   - Access latency is very low.
   - Relational databases don't handle the long tail of data well. Once the indexes get large, random access is expensive.
   - Other proven chat apps use KV stores, for example Facebook Messenger and Discord.


Data models for one-to-one chat and group chat:
   - The primary key is the message id, which also decides message order.
   - For group chat the composite primary key is (channel_id, message_id). 
      - IDs can come from a global 64-bit sequence number generator like Snowflake.
      - A better option is a local sequence number generator, where IDs are only unique within a group.
      - Local IDs are enough because message order only has to hold within one channel, whether one-on-one or group.
      
      <img src="./images/one-to-one-chat.png" alt="One to one chat design" width="300">   
      <img src="./images/group-chat.png" alt="Group chat design" width="300">   


## Step 3: Design Deep Dive

### Service Discovery

<div style="margin-left:3rem">
   <img src="./images/zookeeper.png" alt="Zookeeper" width="400">   
</div>

- Service discovery recommends the best chat server for a client, based on things like geographical location and server capacity. 
- **Apache Zookeeper** is used to allocate chat servers on those criteria.
- Spreads load evenly and keeps latency down.


### Messaging Flows
#### One-on-One Chat


1. User A sends a message to Chat Server 1.
2. Chat Server 1 gets a unique message ID and stores the message in a key-value store.
3. If User B is online, the message is forwarded to Chat Server 2, which holds User B's persistent WebSocket connection.
4. If User B is offline, a push notification is sent.



#### Group Chat

<div style="margin-left:3rem">
   <img src="./images/group-chat-flow.png" alt="Group Chat Flow" width="400">  
</div>

- Each message is copied into every recipient's inbox in the group.
- Sync is simpler this way, but it gets expensive for larger groups.
- A recipient can get messages from many senders. Each recipient has an inbox (message sync queue) holding messages from different senders.

---

#### Message Synchronization

Many users have more than one device, so messages have to be synced across them.
Each device keeps a variable called cur_max_message_id, the latest message ID on that device. A message counts as new if it meets both conditions:

<div style="margin-left:3rem">
   <img src="./images/message-synchronization.png" alt="Message Synchronization"  width="400">  
</div>

- The recipient ID equals the currently logged-in user ID.
- The message ID in the key-value store is larger than cur_max_message_id

---

### Online Presence
1. **Heartbeat Mechanism:** 
   <div style="margin-left:3rem">
      <img src="./images/heartbeat-mechanism.png" alt="Heartbeat Mechanism" width="400"> 
   </div>
   
   - Clients send heartbeats to the presence servers at intervals to show they're online. 
   - If no heartbeat arrives within a threshold (e.g. x = 30), the user is marked offline.

     

2. **Fanout Model:** 

   <div style="margin-left:3rem">
      <img src="./images/fanout-presence.png" alt="Fanout Presence" width="400"> 
   </div>

   - Presence updates are pushed to friends with publish-subscribe, one channel per friend pair.
   - When User A's status changes, A publishes the event to three channels: A-B, A-C, and A-D. 
   - Users B, C, and D subscribe to those channels respectively, and that's how they get the status update.
   - This works for small groups.


---

## Additional Considerations
### Scalability
- **Horizontal Scaling:** Add servers as users grow.
- **Load Balancing:** Spread traffic evenly across servers.
- **Caching:** Less database load, lower latency.

### Error Handling
- **Retry Mechanisms:** Message delivery failures are handled with retries and queuing.
- **Server Failures:** Service discovery allocates a new server when one fails.

### Future Extensions
1. **Media Support:** Photos and videos, with compression and cloud storage.
2. **End-to-End Encryption:** Message privacy.
3. **Client-Side Caching:** Less data transfer.
4. **Improved Load Times:** Geographically distributed caching networks.

