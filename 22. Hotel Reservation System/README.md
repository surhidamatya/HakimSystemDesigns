# Chapter 22: Hotel Reservation System

## Introduction
This chapter designs a **hotel reservation system**, similar to Marriott International.

The same design applies to Airbnb, flight reservation and movie ticket booking.

---

## Step 1: Understand the Problem and Establish Design Scope
Before designing, ask the interviewer questions to pin down the scope:
 - C: What is the scale of the system?
 - I: We're building a website for a hotel chain \w 5000 hotels and 1mil rooms
 - C: Do customers pay when they make a reservation or when they arrive at the hotel?
 - I: They pay in full when making reservations.
 - C: Do customers book hotel rooms through the website only? Do we have to support other reservation options such as phone calls?
 - I: They make bookings through the website or app only.
 - C: Can customers cancel reservations?
 - I: Yes
 - C: Other things to consider?
 - I: Yes, we allow overbooking by 10%. Hotel will sell more rooms than there actually are. Hotels do this in anticipation that clients will cancel bookings.
 - C: Since there's not much time, we'll focus on: hotel-related page, hotel-room details page, reserve a room, admin panel, support overbooking.
 - I: Sounds good.
 - I: One more thing: hotel prices change all the time. Assume a hotel room's price changes every day.
 - C: OK.

### **Non-functional requirements**
 - Support high concurrency. Many customers might try to book the same hotel during peak season.
 - Moderate latency. Low latency is ideal when a user makes a reservation, but a few seconds to process it is acceptable.

### **Back-of-the-envelope estimation**
 - 5000 hotels and 1mil rooms in total
 - Assume 70% of rooms are occupied and average stay duration is 3 days
 - Estimated daily reservations - 1mil * 0.7 / 3 = ~240k reservations per day
 - Reservations per second - 240k / 10^5 seconds in a day = ~3. Average reservation TPS is low.

Now the QPS. Assume three steps to reach the reservation page and a 10% conversion rate per page.
Then for 3 reservations there must be 30 views of the reservation page and 300 views of the hotel room detail page.

<div style="margin-left:3rem">
    <img src="./images/qps-estimation.png" alt="qps-estimation" width="500" />
</div>

---

## Step 2: Propose High-Level Design and Get Buy-In
API design, data model, high-level design.

### **API Design**
These are the core endpoints (RESTful) needed to support a hotel reservation system.

A full system would need a bigger API, with room search on lots of criteria. We skip that here
because it isn't technically challenging, so it's out of scope.

**Hotel-related API**
 - `GET /v1/hotels/{id}` - get detailed info about a hotel
 - `POST /v1/hotels` - add a new hotel. Only available to ops
 - `PUT /v1/hotels/{id}` - update hotel info. Only available to ops
 - `DELETE /v1/hotels/{id}` - delete a hotel. API is only available to ops

**Room-related API**
 - `GET /v1/hotels/{id}/rooms/{id}` - get detailed information about a room
 - `POST /v1/hotels/{id}/rooms` - Add a room. Only available to ops
 - `PUT /v1/hotels/{id}/rooms/{id}` - Update room info. Only available to ops
 - `DELETE /v1/hotels/{id}/rooms/{id}` - Delete a room. Only available to ops

**Reservation-related API**
 - `GET /v1/reservations` - get reservation history of current user
 - `GET /v1/reservations/{id}` - get detailed info about a reservation
 - `POST /v1/reservations` - make a new reservation
 - `DELETE /v1/reservations/{id}` - cancel a reservation

Example request to make a reservation:

```
{
  "startDate":"2021-04-28",
  "endDate":"2021-04-30",
  "hotelID":"245",
  "roomID":"U12354673389",
  "reservationID":"13422445"
}
```

`reservationID` is an idempotency key that prevents double booking. Details in the [concurrency section](#concurrency-issues)

### **Data model**
Before choosing a database, look at the access patterns.

Queries we need to support:
 - View detailed info about a hotel
 - Find available types of rooms given a date range
 - Record a reservation
 - Look up a reservation or past history of reservations

The estimates say the scale isn't large, but we need to be ready for traffic surges.

We choose a relational database because:
 - Relational DBs work well for read-heavy, less write-heavy systems.
 - NoSQL databases are normally optimized for writes, but we won't have many, since only a fraction of the users who visit the site make a reservation.
 - Relational DBs give ACID guarantees. Without them it's hard to prevent problems like negative balance, double charge, etc.
 - Relational DBs model this data easily, since the structure is very clear.

Schema design:

<div style="margin-left:3rem">
    <img src="./images/schema-design.png" alt="schema-design" width="500" />
</div>

Most fields are self-explanatory. The only one worth mentioning is `status`, which represents the state machine of a given reservation:

<div style="margin-left:3rem">
    <img src="./images/status-state-machine.png" alt="status-state-machine" width="500" />
</div>

This data model fits something like Airbnb, but not hotels, where users don't reserve a particular room but a room type.
They reserve a type of room, and a room number is chosen at the point of reservation.

We fix this in the [Improved Data Model](#improved-data-model) section.

### **High-level Design**
We chose a microservice architecture, which has become very popular in recent years:

<div style="margin-left:3rem">
    <img src="./images/high-level-design.png" alt="high-level-design" width="500" />
</div>

 - **Users**: book a hotel room on their phone or computer
 - **Admin**: perform administrative functions such as refunding/cancelling a payment, etc
 - **CDN**: caches static resources such as JS bundles, images, videos, etc
 - **Public API Gateway**: fully-managed service which supports rate limiting, authentication, etc.
 - **Internal APIs**: only visible to authorized personnel. Usually protected by a VPN.
 - **Hotel service**: provides detailed information about hotels and rooms. Hotel and room data is static, so it can be cached aggressively.
 - **Rate service**: provides room rates for different future dates. Prices in this domain depend on how full a hotel is on a given day.
 - **Reservation service**: receives reservation requests and reserves hotel rooms. Also tracks room inventory as reservations are made/cancelled.
 - **Payment service**: processes payments and updates reservation statuses on success.
 - **Hotel management service**: available to authorized personnel only. Allows certain administrative functions for managing and viewing reservations, hotels, etc.

Services can talk to each other over an RPC framework such as gRPC.

---

## Step 3: Design Deep Dive
Topics:
 - Improved data model
 - Concurrency issues
 - Scalability
 - Resolving data inconsistency in microservices

### **Improved data model**
As noted earlier, the API and schema have to change so we can reserve a type of room instead of a particular one.

In the reservation API we no longer reserve a `roomID`, we reserve a `roomTypeID`:

```
POST /v1/reservations
{
  "startDate":"2021-04-28",
  "endDate":"2021-04-30",
  "hotelID":"245",
  "roomTypeID":"12354673389",
  "roomCount":"3",
  "reservationID":"13422445"
}
```

Updated schema:

<div style="margin-left:3rem">
    <img src="./images/updated-schema.png" alt="updated-schema" width="500" />
</div>

 - **room**: contains information about a room
 - **room_type_rate**: contains information about prices for a given room type
 - **reservation**: records guest reservation data
 - **room_type_inventory**: stores inventory data about hotel rooms. 

`room_type_inventory` is the more interesting table, so here are its columns:
 - **hotel_id**: id of hotel
 - **room_type_id**: id of a room type
 - **date**: a single date
 - **total_inventory**: total number of rooms minus those that are temporarily taken off the inventory.
 - **total_reserved**: total number of rooms booked for given (hotel_id, room_type_id, date)

The table could be designed other ways, but one row per (hotel_id, room_type_id, date) makes
reservation management and queries easier.

The rows are pre-populated by a daily CRON job.

Sample data:
| hotel_id | room_type_id | date       | total_inventory | total_reserved |
|----------|--------------|------------|-----------------|----------------|
| 211      | 1001         | 2021-06-01 | 100             | 80             |
| 211      | 1001         | 2021-06-02 | 100             | 82             |
| 211      | 1001         | 2021-06-03 | 100             | 86             |
| 211      | 1001         | ...        | ...             |                |
| 211      | 1001         | 2023-05-31 | 100             | 0              |
| 211      | 1002         | 2021-06-01 | 200             | 16             |
| 2210     | 101          | 2021-06-01 | 30              | 23             |
| 2210     | 101          | 2021-06-02 | 30              | 25             |

Sample SQL query to check the availability of a type of room:

```
SELECT date, total_inventory, total_reserved
FROM room_type_inventory
WHERE room_type_id = ${roomTypeId} AND hotel_id = ${hotelId}
AND date between ${startDate} and ${endDate}
```

Checking availability for a specified number of rooms with that data (overbooking is supported):

```
if (total_reserved + ${numberOfRoomsToReserve}) <= 110% * total_inventory
```

Storage estimate:
 - We have 5000 hotels.
 - Each hotel has 20 types of rooms.
 - 5000 * 20 * 2 (years) * 365 (days) = 73mil rows

73 million rows isn't much, and a single database server can handle it.
Still, it makes sense to set up read replication (possibly across zones) for high availability.

Follow-up question: what if reservation data is too large for a single database?
 - Store only current and future reservation data. Reservation history can move to cold storage.
 - Database sharding: shard by `hash(hotel_id) % servers_cnt`, since our queries always include `hotel_id`.

### **Concurrency issues**
Double booking is the next problem.

Two cases:
 - Same user clicks on "book" twice
 - Multiple users try to book a room at the same time

The first problem:

<div style="margin-left:3rem">
    <img src="./images/double-booking-single-user.png" alt="double-booking-single-user" width="500" />
</div>

Two ways to solve it:
 - Client-side handling - the front-end can disable the book button once clicked. If a user has javascript disabled, though, the button won't gray out.
 - Idempotent API - add an idempotency key to the API, so a user can execute an action once no matter how many times the endpoint is called:

<div style="margin-left:3rem">
    <img src="./images/idempotency.png" alt="idempotency" width="500" />
</div>

How the flow works:
 - A reservation order is generated while you're filling in your details and making a booking. It's generated using a globally unique identifier.
 - Submit reservation 1 using the `reservation_id` generated in the previous step.
 - If "complete booking" is clicked a second time, the same `reservation_id` is sent and the backend detects a duplicate reservation.
 - The duplicate is avoided by putting a unique constraint on the `reservation_id` column, so multiple records with that id can't be stored in the DB.

<div style="margin-left:3rem">
    <img src="./images/unique-constraint-violation.png" alt="unique-constraint-violation" width="500" />
</div>

What if multiple users make the same reservation?

<div style="margin-left:3rem">
    <img src="./images/double-booking-multiple-users.png" alt="double-booking-multiple-users" width="500" />
</div>

 - Assume the transaction isolation level is not serializable
 - User 1 and 2 try to book the same room at the same time.
 - Transaction 1 checks if there are enough rooms - there are
 - Transaction 2 checks if there are enough rooms - there are
 - Transaction 2 reserves the room and updates the inventory
 - Transaction 1 also reserves the room, as it still sees 99 `total_reserved` rooms out of 100.
 - Both transactions commit successfully

Some form of locking solves this:
 - Pessimistic locking
 - Optimistic locking
 - Database constraints

The SQL we use to reserve a room:

```sql
# step 1: check room inventory
SELECT date, total_inventory, total_reserved
FROM room_type_inventory
WHERE room_type_id = ${roomTypeId} AND hotel_id = ${hotelId}
AND date between ${startDate} and ${endDate}

# For every entry returned from step 1
if((total_reserved + ${numberOfRoomsToReserve}) > 110% * total_inventory) {
  Rollback
}

# step 2: reserve rooms
UPDATE room_type_inventory
SET total_reserved = total_reserved + ${numberOfRoomsToReserve}
WHERE room_type_id = ${roomTypeId} AND hotel_id = ${hotelId}
AND date between ${startDate} and ${endDate}

Commit
```

#### Option 1: Pessimistic locking
Pessimistic locking stops simultaneous updates by locking a record while it's being updated.

In MySQL this is done with `SELECT... FOR UPDATE`, which locks the rows the query selects until the transaction commits.

<div style="margin-left:3rem">
    <img src="./images/pessimistic-locking.png" alt="pessimistic-locking" width="500" />
</div>

Pros:
 - Stops applications from updating data that is being changed
 - Easy to implement, and avoids conflict by serializing updates. Useful when there is heavy data contention.

Cons:
 - Deadlocks may occur when multiple resources are locked.
 - Doesn't scale: if a transaction is locked for too long, every other transaction trying to access the resource is affected.
 - The impact is severe when the query selects a lot of resources and the transaction is long-lived.

The author doesn't recommend this approach because of the scalability issues.

#### Option 2: Optimistic locking
Optimistic locking lets multiple users try to update a record at the same time.

Two common implementations: version numbers and timestamps. Version numbers are recommended because server clocks can be inaccurate.

<div style="margin-left:3rem">
    <img src="./images/optimistic-locking.png" alt="optimistic-locking" width="500" />
</div>

 - A new `version` column is added to the database table
 - Before a user modifies a database row, the version number is read
 - When the user updates the row, the version number is increased by 1 and written back to the database
 - Database validation rejects the insert if the new version number isn't greater than the previous one

Optimistic locking is usually faster than pessimistic locking, since nothing in the database is locked.
Performance tends to drop when concurrency is high, though, because that causes a lot of rollbacks.

Pros:
 - It stops applications from editing stale data
 - No lock needed in the database
 - Preferred when data contention is low, ie update conflicts are rare

Cons:
 - Performance is poor when data contention is high

Optimistic locking is a good fit here, since reservation QPS isn't very high.

#### Option 3: Database constraints
Very similar to optimistic locking, but the guardrail is a database constraint:

```
CONSTRAINT `check_room_count` CHECK((`total_inventory * 1.1 - total_reserved` >= 0))
```

<div style="margin-left:3rem">
    <img src="./images/database-constraint.png" alt="database-constraint" width="500" />
</div>

Pros:
 - Easy to implement
 - Works well when data contention is small

Cons:
 - Like optimistic locking, performs poorly when data contention is high
 - Database constraints can't be version-controlled as easily as application code
 - Not all databases support constraints

This is another good option for a hotel reservation system, because it's easy to implement.

### **Scalability**
The load on a hotel reservation system is usually not high.

The interviewer might ask what happens if the system is adopted by a larger, popular travel site such as booking.com.
Then QPS can be 1000 times larger.

In that case you need to know where the bottlenecks are. All the services are stateless, so they scale easily by replication.

The database is stateful, and how to scale it is less obvious.

One way is database sharding: split the data across multiple databases, each holding a portion.

We can shard on `hotel_id`, since all queries filter on it.
Assuming QPS is 30,000, after sharding into 16 shards each shard handles 1875 QPS, which a single MySQL cluster can take.

<div style="margin-left:3rem">
    <img src="./images/database-sharding.png" alt="database-sharding" width="500" />
</div>

We can also cache room inventory and reservations in Redis, with a TTL so data for past days expires.

<div style="margin-left:3rem">
    <img src="./images/inventory-cache.png" alt="inventory-cache" width="500" />
</div>

Inventory is stored by `hotel_id`, `room_type_id` and `date`:

```
key: hotelID_roomTypeID_{date}
value: the number of available rooms for the given hotel ID, room type ID and date.
```

Data consistency is async and handled by a CDC streaming mechanism: database changes are read and applied to a separate system.
Debezium is a popular option for syncing database changes to Redis.

With this setup the cache and database can be inconsistent for a while.
That's fine here, because the database will stop us from making an invalid reservation.

It causes a UI issue: the user has to refresh the page to see that "there are no more rooms left".
But that can happen anyway, eg if a person hesitates a long time before making a reservation.

Caching pros:
 - Reduced database load
 - High performance, as Redis keeps data in memory

Caching cons:
 - Keeping cache and DB consistent is hard. We need to think about how the inconsistency affects user experience.

### **Data consistency among services**
A monolithic application can use a shared relational database to keep data consistent.

In our microservice design we took a hybrid approach: some services are separate,
but the reservation and inventory APIs are handled by the same service.

We did this to use the relational database's ACID guarantees for consistency.

The interviewer might push back, since this isn't pure microservices, where each service has its own database:

<div style="margin-left:3rem">
    <img src="./images/microservices-vs-monolith.png" alt="microservices-vs-monolith" width="500" />
</div>

That can cause consistency issues. In a monolithic server, a relational DB's transactions give us atomic operations:

<div style="margin-left:3rem">
    <img src="./images/atomicity-monolith.png" alt="atomicity-monolith" width="500" />
</div>

Guaranteeing that atomicity is harder when the operation spans multiple services:

<div style="margin-left:3rem">
    <img src="./images/microservice-non-atomic-operation.png" alt="microservice-non-atomic-operation" width="500" />
</div>

Well-known techniques for these inconsistencies:
 - **Two-phase commit**: a database protocol that guarantees atomic transaction commit across multiple nodes. 
   It isn't performant, since one lagging node blocks the operation on all nodes.
 - **Saga**: a sequence of local transactions, where compensating transactions are triggered if any step in a workflow fails. This is eventually consistent.

Fixing data inconsistency across microservices is hard and adds complexity to the system.
Weigh whether the cost is worth it, given our pragmatic approach of keeping dependent operations inside the same relational database.

---

## Step 4: Wrap Up
The design for a hotel reservation system, step by step:
 - Gathered requirements and did back-of-the-envelope calculations to get the scale
 - Presented the API Design, Data Model and system architecture in the high-level design
 - In the deep dive, looked at alternative database schema designs as requirements changed
 - Covered race conditions and solutions: pessimistic/optimistic locking, database constraints
 - Scaling via database sharding and caching
 - Handling data consistency across multiple microservices
