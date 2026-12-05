# Chapter 10: Design a Notification System

## Introduction
A **notification system** sends timely updates to users: product news, events, offers, alerts. Three channels:
1. **Push notifications** (mobile or desktop),
2. **SMS messages**, and
3. **Emails**.

The chapter designs a system that can send millions of notifications a day.

---

## Step 1: Understanding the Problem
### Requirements
- **Notification Types:** Push, SMS, and email.
- **Delivery:** Soft real-time, with minimal delay.
- **Platforms:** iOS, Android, and desktop.
- **Triggers:** Client applications, or scheduled on the server.
- **Scale:**
  - **Push Notifications:** 10 million/day,
  - **SMS:** 1 million/day,
  - **Emails:** 5 million/day.
- **Opt-out:** Users can turn off specific notification types.

---

## Step 2: High-Level Design

### Components

1. **Notification Types:**
   - **iOS Push Notifications:** **Apple Push Notification Service (APNS)**.
   - **Android Push Notifications:** **Firebase Cloud Messaging (FCM)**.
   - **SMS Messages:** Third-party services like Twilio or Nexmo.
   - **Emails:** Commercial email services like SendGrid or Mailchimp.

2. **Contact Info Gathering:**
   <div style="margin-left:3rem">
      <img src="./images/contact-info-gathering.png" alt="Contact Info Gathering" width="500">
   </div>

   - Collect device tokens, phone numbers, or email addresses when the user installs the app or signs up.
   - Store contact info in the database:
     - **Device Tokens Table:** For push notifications.
     - **User Table:** For emails and phone numbers.


3. **Notification Sending Flow:**

   <div style="margin-left:3rem">
      <img src="./images/high-level-design.png" alt="High Level Design" width="500">
   </div>

   - **Trigger Services:**
      - Generate the events that start a notification (e.g., billing reminders, shipping updates).
      - A service can be a micro-service, a cron job, or a distributed system that triggers notification events.
   - **Notification Server:** 
      - Gives services APIs for sending notifications. 
      - Does basic validation of emails and phone numbers.
      - Queries the database or cache for the data needed to render a notification.
   - **Third-Party Services:** Deliver the notifications to users.

     

### Challenges in Initial Design
- **Single Point of Failure (SPOF):** One notification server going down takes the whole system with it.
- **Scalability:** Databases, caches, and processing components can't be scaled independently.
- **Performance Bottlenecks:** Sending notifications takes a lot of resources.

### Improved Design

   <div style="margin-left:3rem">
      <img src="./images/improved-design.png" alt="Improved Design" width="500">
   </div>

- Move databases and caches out of the notification server.
- **Horizontal scaling**: add multiple notification servers.
- Use **message queues** to decouple components.
   -  The queues act as a buffer when a large volume of notifications goes out.
- Workers pull notification events from the queues and send them to the matching third-party service.

   

---

## Step 3: Design Deep Dive

### Reliability
1. **Prevent Data Loss:** 
   <div style="margin-left:3rem">
   <img src="./images/data-loss.png" alt="Data Loss" width="400">
   </div>

   - Persist notification data in a database and add a retry mechanism. 
   - The notification log database is there for persistence.


2. **Deduplication:** 
   - Check event IDs so the same notification isn't sent twice.
   - When an event arrives, check its ID against ones already seen. If it was seen, discard it. Otherwise send the notification. 


### Additional Components
   <div style="margin-left:3rem">
   <img src="./images/events-tracking.png" alt="Events Tracking" width="400">
   </div>

1. **Notification Templates:** Preformatted templates keep notifications consistent and cheaper to build.
2. **Notification Settings:**
   - Users opt in or out per channel (push, SMS, or email).
   - Kept in a notification settings table.
3. **Rate Limiting:** Cap how often a user gets notifications.
4. **Retry Mechanism:** Retry when a third-party service fails.
5. **Monitoring Queues:** Watch queued notifications so workers can be scaled dynamically.
6. **Event Tracking:** Collect metrics like open rate, click rate, and engagement.


### Security
- **AppKey** and **AppSecret** authenticate and secure the push notification APIs.

### Notification Flow

   <div style="margin-left:3rem">
   <img src="./images/updated-design.png" alt="Updated Design" width="500">
   </div>

1. Trigger services call the APIs to send notifications.
2. Notification servers validate requests and fetch metadata from caches or databases.
3. Notification events go to message queues.
4. Workers process the events and call the third-party services.
5. Third-party services deliver the notifications to users.


---

## Optimizations
1. **Horizontal Scaling:** More notification servers to spread the load.
2. **Message Queues:** Decouple processing to handle high volumes.
3. **Caching:** Cache frequently accessed data to cut latency.
4. **Geographic distribution:** Optimize message delivery geographically for better performance.

