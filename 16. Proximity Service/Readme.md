# Chapter 16: Proximity Service

## Introduction
A **proximity service** finds nearby places: restaurants, hotels, gas stations and other businesses. Google Maps and Yelp both use one to show places within a given radius of the user.


## Step 1: Understanding the Problem and Establishing Scope

### **Functional Requirements**
1. Search for businesses based on the user's location (latitude, longitude) and a search radius.
2. Business owners can add, update or delete businesses (not real-time).
3. Return detailed business information on request.

### **Non-Functional Requirements**
- **Low latency**: quick responses for users.
- **Data privacy**: comply with GDPR and CCPA.
- **High availability**: handle peak-hour spikes in busy areas.

### **Back-of-the-Envelope Estimation**
- 100 million daily active users.
- 200 million businesses in the system.
- Search QPS:
  - Each user makes 5 searches per day.
  - Search QPS = (100M × 5) / 10^5 ≈ **5,000 QPS** (a day is 86,400 seconds, rounded up to 10^5).

---

## Step 2: High-Level Design

### **API Design**
#### **Search Nearby Businesses**
GET /v1/search/nearby

- Request parameters:
  - `latitude`: user's latitude.
  - `longitude`: user's longitude.
  - `radius`: search radius (default: 5000m).

#### **Business APIs**
| API Endpoint                     | Description                                      |
|-----------------------------------|--------------------------------------------------|
| `GET /v1/businesses/{id}`         | Fetch detailed business info                    |
| `POST /v1/businesses`             | Add a new business                              |
| `PUT /v1/businesses/{id}`         | Update business details                         |
| `DELETE /v1/businesses/{id}`      | Remove a business from the system               |


### **Data Model**
- Read volume is high because two features get used constantly, so a relational database such as MySQL is a good fit.
  - Search for nearby businesses
  - View the detailed information of a business

### **Data Schema**
- The main tables are the business table and the geospatial index table.
- The business table holds the detailed information about a business.

### **High-Level System Architecture**
The system has two parts: a location-based service (LBS) and a business service.

<div style="margin-left:3rem">
    <img src="./images/high-level-design.png" alt="HLD" width="400" />
</div>

- **Location-Based Service (LBS)**:
  - Handles location-based search queries.
  - Read-heavy, no write requests.
  - QPS is high, especially at peak hours in dense areas. The service is stateless.
- **Business Service**: handles two kinds of requests.
  - Business owners create, update or delete businesses.
  - Customers view detailed information about a business.
- **Load Balancer**: routes traffic to the LBS and the business service.
- **Database Cluster**:
  - Primary-replica setup, since the load is read-heavy.
  - What the LBS reads from a replica can lag behind what the primary has written.
  - That's fine here because business information isn't updated in real time.


---

## Step 3: Algorithms for Fetching Nearby Businesses

### **Option 1: Two-Dimensional Search (Naive Approach)**

<div style="margin-left:3rem">
    <img src="./images/2d-search.png" alt="2D" width="250" />
</div>

The obvious way: draw a circle with a pre-defined radius and find all businesses inside it.

**SQL Query:**
```
SELECT business_id, latitude, longitude
FROM business
WHERE (latitude BETWEEN :lat - radius AND :lat + radius)
AND (longitude BETWEEN :long - radius AND :long + radius);
```
**Problems:**
- Inefficient: scans the whole table.
- Limited by one-dimensional indexes (latitude/longitude).

Building an index on the longitude and latitude columns helps a little, but it's still very slow.

### Better Approach
- The problem with the last approach is that a database index only speeds up search in one dimension.
- Better: map the two-dimensional data onto one dimension with a geospatial index.
  - Hash: even grid, geohash
  - Tree: quadtree, Google S2, R-tree

  <div style="margin-left:3rem">
    <img src="./images/geospatial-index-types.png" alt="2D" width="500" />
  </div>


### **Option 2: Evenly Divided Grid**

  <div style="margin-left:3rem">
    <img src="./images/even-grid.png" alt="Even Grid" width="400" />
  </div>

- Divides the world into fixed-size grids.
- Issue: businesses aren't spread evenly. Cities are dense, rural areas are sparse.

### **Option 3: Geohash**
- Split the planet into four quadrants along the prime meridian and the equator. Then split each grid into four smaller grids.
- Each grid is represented by alternating between longitude and latitude bits.
- Repeat the subdivision.

  <div style="margin-left:3rem">
    <img src="./images/geohash.png" alt="Geohash" width="300" />
    <img src="./images/geohash-1.png" alt="Geohash" width="285" />
  </div>


- Encodes latitude and longitude into a single alphanumeric string. There are 12 precision levels.
- The hierarchical grid structure makes searching efficient.
- Pick the precision by using the minimal geohash length that covers the radius, per this table.
  <div style="margin-left:3rem">
    <img src="./images/geohash-radius-mapping.png" alt="Geohash Radius" width="400" />
  </div>
- The longer the shared prefix between two geohashes, the closer they are.

- **Challenges**:
  <div style="margin-left:3rem">
    <img src="./images/boundary-issue.png" alt="Boundary Issue" width="300" />
  </div>

  - Boundary issues: businesses near grid edges can get left out.
    - Two locations can be very close but share no prefix at all (they can be on opposite sides of the equator).
    - Two locations can share a long prefix but belong to different geohashes.
  - Fix: search the neighboring grids too.


### **Option 4: Quadtree**

  A quadtree is a tree that recursively divides a two-dimensional space into four quadrants. Each internal node has exactly four children, one per sub-region.
  - It's an in-memory data structure. It runs on each LBS server and is built at server startup.

  <div style="margin-left:3rem">
    <img src="./images/quadtree.png" alt="Quadtree" width="500" />
  </div>

  - The root is split into 4 quadrants again and again until no node holds more than x businesses (100 in this case).

  <div style="margin-left:3rem">
    <img src="./images/building-quadtree.png" alt="Building Quadtree" width="500" />
  </div>

- The index doesn't take much memory (typically GBs) and fits on one server.
- Building the tree is O(n log n), so it can take a few minutes.
- Good for k-nearest search queries (e.g. find the closest gas station).

  <div style="margin-left:3rem">
    <img src="./images/realworld-quadtree.png" alt="Real World Quadtree" width="400" />
  </div>

#### Operational considerations
 - With around 200 million businesses, building the quadtree at server start takes a few minutes.
 - A server can't serve traffic while it builds the tree, so roll a new release out incrementally to a subset of servers.
 - When a business is added or updated, the easiest approach is to rebuild the quadtree incrementally. This causes a lot of cache invalidation.
 - Updating the quadtree on the fly is also possible but more complex to implement (needs a locking mechanism).

### **Option 5: Google S2**
Maps a sphere to a 1D index based on the Hilbert curve. Two points that are close on the Hilbert curve are close in 1D space.


  <div style="margin-left:3rem">
    <img src="./images/hilbert-curve.png" alt="Hilbert curve" width="300" />
    <img src="./images/geofence.png" alt="Geofence" width="355" />
  </div>

- Divides the earth into small cells using a Hilbert curve.
- Good for geofencing because it can cover arbitrary areas with varying levels.
- Geofencing also lets you define parameters around the area of interest.
- Another advantage: instead of a fixed level of precision, you can specify a min level, a max level and a max number of cells in S2.


## Tradeoff Comparison

#### Geohash
- Easy to use and implement. No tree to build or rebuild.
- Supports fixed-radius results.
- Updating the index is easy.
- Can't adjust the grid size to population density.

#### Quadtree
- Slightly harder to implement.
- Supports fetching the k-nearest businesses.
- Can adjust the grid size to population density.
- Updating the index is more complicated, since the whole tree might need a rebuild.

---

## Step 4: Scaling the Database and Caching Strategy

### **Scaling the Business Table**
- Sharding by business ID spreads data evenly.
- Each business gets its own row in the table.

| Geohash | Business ID |
|---------|------------|
| 9q9hvu  | 343        |
| 9q9hvu  | 347        |
| 9q9hvu  | 112        |

### **Scaling the Geospatial Index**
- Sharding probably isn't a good fit for the geohash table. Everything fits on a single server, so there's no technical reason to shard.
- Better to add read replicas to share the read load.



---

### **Cache Strategy**
The obvious cache key is the location coordinate, but it has problems:
 - GPS coordinates aren't accurate.
 - The user can move, which changes the coordinate.
 - A better key is the geohash.

| Cache Key  | Cache Value |
|------------|------------|
| `geohash`  | List of business IDs in that grid |
| `business_id` | Business details (name, address, reviews, etc.) |

---

## Step 5: Deployment Strategy and Final Architecture

### **Region and Availability Zones**
- Deploy the LBS and the business service across multiple regions.

### **Handling Real-Time Updates**
- Business updates are batch processed daily.

### **Final System Architecture**


  <div style="margin-left:3rem">
    <img src="./images/final-design.png" alt="Final Design" width="500" />
  </div>


The final algorithm looks like this:

## Steps to Retrieve Nearby Businesses
1. **User request:**
   - A user searches for restaurants within 500 meters.
   - The client sends latitude (37.776720), longitude (-122.416730) and radius (500m) to the load balancer.

2. **Request forwarding:**
   - The load balancer (LB) forwards the request to the location-based service (LBS).

3. **Geohash calculation:**
   - The LBS finds the geohash length that matches the radius.
   - Using the reference table, 500m corresponds to geohash length 6.

4. **Fetching neighboring geohashes:**
   - The LBS calculates the neighboring geohashes to cover nearby areas.
   - The result is a list:
     ```
     [my_geohash, neighbor1_geohash, neighbor2_geohash, ..., neighbor8_geohash]
     ```

5. **Fetching business IDs from Redis:**
   - For each geohash in the list, the LBS queries the geohash Redis server for business IDs.
   - The queries run in parallel to keep latency down.

6. **Retrieving and ranking businesses:**
   - The LBS fetches full business details from the business info Redis server.
   - Businesses are sorted by distance from the user's location.
   - The ranked results go back to the client.

## Optimizations
- Parallel Redis calls: cut response time.
- Geohash indexing: efficient spatial queries.
- Caching: faster lookup and retrieval of business data.

---

### **Choosing the Best Indexing Method**
| Indexing Method | Pros | Cons |
|----------------|------|------|
| **Geohash** | Easy to implement, efficient for proximity search | Boundary issues, fixed grid size |
| **Quadtree** | Dynamically adjusts to density, supports k-nearest queries | More complex, requires tree rebalancing |
| **Google S2** | Advanced geofencing, used in Google Maps | Harder to implement |

---

## References
1. [Geohash Algorithm](https://www.movable-type.co.uk/scripts/geohash.html)
2. [Quadtree Indexing](https://en.wikipedia.org/wiki/Quadtree)
3. [Google S2 Geometry](https://s2geometry.io/)


