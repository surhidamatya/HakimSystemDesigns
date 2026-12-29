# Chapter 18: Google Maps

## Introduction

We design a simple version of **Google Maps**.

Some facts about google maps:
 * Started in 2005
 * Services: satellite imagery, street maps, real-time traffic conditions, route planning
 * By 2021: 1bil daily active users, 99% coverage of the world, 25mil updates daily of real-time location info

---

## Step 1: Understand the Problem and Establish Design Scope

Sample Q&A between candidate and interviewer:
 * C: How many daily active users are we dealing with?
 * I: 1bil DAU
 * C: What features should we focus on?
 * I: Location update, navigation, ETA, map rendering
 * C: How large is road data? Do we have access to it?
 * I: We obtained road data from various sources, it's TBs of raw data
 * C: Should we take traffic conditions into consideration?
 * I: Yes, we should for accurate time estimations
 * C: How about different travel modes - by foot, biking, driving?
 * I: We should support those
 * C: How about multi-stop directions?
 * I: Let's not focus on that for scope of interview
 * C: Business places and photos?
 * I: Good question, but no need to consider those

Three features in scope: user location update, navigation service including ETA, and map rendering.

### **Non-functional requirements**

- **Accuracy**: users shouldn't get wrong directions
- **Smooth navigation**: map rendering should feel smooth
- **Data and battery usage**: the client should use as little data and battery as possible. Matters on mobile.
- General availability and scalability requirements

### **Map 101**

Some map concepts to know before the design.

#### Positioning system

The world is a sphere rotating on its axis. A position is defined by latitude (how far north/south) and longitude (how far east/west):

<div style="margin-left:3rem">
    <img src="./images/partitioning-system.png" alt="partitioning-system" width="500" />
</div>

#### Going from 3D to 2D

Translating points from 3D to a 2D plane is called "map projection".

There are many ways to do it, each with pros and cons. Almost all distort the actual geometry.

<div style="margin-left:3rem">
    <img src="./images/map-projections.png" alt="map-projections" width="500" />
</div>

Google maps uses a modified Mercator projection called "Web Mercator".

#### Geocoding

Geocoding converts addresses to geographic coordinates.

The reverse is called "reverse geocoding".

One way to do it is interpolation, using data from different sources (eg GIS-es) where the street network is mapped to geo coordinate space.

#### Geohashing

Geohashing is an encoding system that turns a geographic area into a string of letters and digits.

It treats the world as a flattened surface and recursively sub-divides it into four quadrants:

<div style="margin-left:3rem">
    <img src="./images/geohashing.png" alt="geohashing" width="500" />
</div>

#### Map rendering

Rendering works by tiling. Instead of rendering the entire map as one big custom image, the world is broken into smaller tiles.

The client downloads only the tiles it needs and stitches them together like a mosaic.

There are different tiles for different zoom levels, and the client picks the ones that match its zoom level.

Eg, zoomed all the way out, the client downloads a single 256x256 tile that represents the whole world.

#### Road data processing for navigation algorithms

In most routing algorithms, intersections are nodes and roads are edges:

<div style="margin-left:3rem">
    <img src="./images/road-representation.png" alt="road-representation" width="500" />
</div>

Most navigation algorithms use a modified version of Dijkstra or A*.

Pathfinding performance is sensitive to graph size. At this scale we can't represent the whole world as one graph and run the algorithm on it.

Instead we use a technique like tiling: subdivide the world into smaller and smaller graphs.

Routing tiles hold references to neighboring tiles, so the algorithm can stitch together a bigger road graph as it moves across connected tiles:

<div style="margin-left:3rem">
    <img src="./images/routing-tiles.png" alt="routing-tiles" width="500" />
</div>

This cuts memory bandwidth a lot, since we only load the tiles needed for a given source/destination pair.

For longer routes, though, stitching together many small, detailed routing tiles would still take too much time and memory. So there are routing tiles at different levels of detail, and the algorithm picks the level that suits the destination:

<div style="margin-left:3rem">
    <img src="./images/map-routing-hierarchical.png" alt="map-routing-hierarchical" width="500" />
</div>

### **Back-of-the-envelope estimation**

Storage needs:
 * map of the world - estimated at ~70pb, based on all the tiles we need to store and accounting for compression of very similar tiles (eg vast desert)
 * metadata - negligible, skip it in the calculation
 * Road info - stored as routing tiles

Navigation request QPS: 1bil DAU at 35min of usage per week -> 5bil minutes per day.
Assuming gps update requests are batched, that comes to 200k QPS, and 1mil QPS at peak load

---

## Step 2: Propose High-Level Design and Get Buy-In

<div style="margin-left:3rem">
    <img src="./images/high-level-design.png" alt="high-level-design" width="500" />
</div>

### **Location service**

<div style="margin-left:3rem">
    <img src="./images/location-service.png" alt="location-service" width="500" />
</div>

Records a user's location updates:
 * location updates are sent every `t` seconds
 * the location data streams can be used to improve the service over time, eg more accurate ETAs, monitoring traffic data, detecting closed roads, analyzing user behavior, etc

Instead of sending location updates to the server constantly, the client can batch them and send batches:

<div style="margin-left:3rem">
    <img src="./images/location-update-batches.png" alt="location-update-batches" width="500" />
</div>

Even with batching, the load at Google Maps scale is still large. So we can use a write-optimized database such as Cassandra.

Kafka can handle stream processing of location updates for further analysis.

Example location update request payload:

```
POST /v1/locations
Parameters
  locs: JSON encoded array of (latitude, longitude, timestamp) tuples.
```

### **Navigation service**

Finds a fast route between A and B in reasonable time (a bit of latency is okay). The route doesn't have to be the fastest, but it has to be accurate.

Example request payload:

```
GET /v1/nav?origin=1355+market+street,SF&destination=Disneyland
```

Example response:

```json
{
  "distance": {"text":"0.2 mi", "value": 259},
  "duration": {"text": "1 min", "value": 83},
  "end_location": {"lat": 37.4038943, "Ing": -121.9410454},
  "html_instructions": "Head <b>northeast</b> on <b>Brandon St</b> toward <b>Lumin Way</b><div style=\"font-size:0.9em\">Restricted usage road</div>",
  "polyline": {"points": "_fhcFjbhgVuAwDsCal"},
  "start_location": {"lat": 37.4027165, "lng": -121.9435809},
  "geocoded_waypoints": [
    {
       "geocoder_status" : "OK",
       "partial_match" : true,
       "place_id" : "ChIJwZNMti1fawwRO2aVVVX2yKg",
       "types" : [ "locality", "political" ]
    },
    {
       "geocoder_status" : "OK",
       "partial_match" : true,
       "place_id" : "ChIJ3aPgQGtXawwRLYeiBMUi7bM",
       "types" : [ "locality", "political" ]
    }
  ],
  "travel_mode": "DRIVING"
}
```

Traffic changes and reroutes aren't handled yet. The deep dive covers those.

### **Map rendering**

The client can't hold the entire set of map tiles, since it's petabytes in size.

Tiles are fetched from the server on demand, based on the client's location and zoom level.

New tiles get fetched when the user zooms in or out, and during navigation when they move toward a new tile.

How to serve the tiles to the client:
 * Build them dynamically. That puts a huge load on the server and makes caching hard
 * Serve them statically, by geohash, which a client can calculate. They can be stored statically and served from a CDN

<div style="margin-left:3rem">
    <img src="./images/static-map-tiles.png" alt="static-map-tiles" width="500" />
</div>

With a CDN, users fetch tiles from the point-of-presence (POP) server closest to them, which keeps latency low:

<div style="margin-left:3rem">
    <img src="./images/cdn-vs-no-cdn.png" alt="cdn-vs-no-cdn" width="500" />
</div>

Two options for determining map tiles:
 * Calculate the geohash for a map tile on the client. If we do, we have to commit to that calculation long-term, because forcing clients to update is hard
 * Or a simple API calculates the tile URLs on behalf of clients, at the cost of an additional API call

<div style="margin-left:3rem">
    <img src="./images/map-tile-url-calculation.png" alt="map-tile-url-calculation" width="500" />
</div>

---

## Step 3: Design Deep Dive

### **Data model**

How each type of data is stored.

#### Routing tiles

The initial road data comes from different sources. It's improved over time using location update data.

Road data is unstructured. A periodic offline processing pipeline transforms the raw data into the graph-based routing tiles the app needs.

We don't need any database features for these tiles, so rather than a database we store them in S3 object storage and cache them aggressively.

Libraries can compress adjacency lists into binary files efficiently.

#### User location data

User location data is useful for updating traffic conditions and for other analysis.

Cassandra fits here since the data is write-heavy.

Example row:

<div style="margin-left:3rem">
    <img src="./images/user-location-data-torw.png" alt="user-location-data-row" width="500" />
</div>

#### Geocoding database

Stores key-value pairs of lat/long pairs and places.

Redis works for this: reads are frequent and writes are rare, and Redis reads are fast.

#### Precomputed images of the world map

As covered, we precompute the map tile images and store them in the CDN.

<div style="margin-left:3rem">
    <img src="./images/precomputed-map-tile-image.png" alt="precomputed-map-tile-image" width="500" />
</div>

### **Services**

#### Location service

Focus here is the database design and how user location is stored.

<div style="margin-left:3rem">
    <img src="./images/location-service-diagram.png" alt="location-service-diagram" width="500" />
</div>

A NoSQL database handles the heavy write load from location updates. We pick availability over consistency, because user location changes often and goes stale as new updates arrive.

Cassandra meets all of these requirements.

Example row we store:

<div style="margin-left:3rem">
    <img src="./images/user-location-row-example.png" alt="user-location-row-example" width="500" />
</div>

 * `user_id` is the partition key, so all location updates for one user are quick to get
 * `timestamp` is the clustering key, so data is stored sorted by the time the update was received

Kafka also streams location updates to the other services that need them:

<div style="margin-left:3rem">
    <img src="./images/location-update-streaming.png" alt="location-update-streaming" width="500" />
</div>

#### Rendering map

Map tiles are stored at various zoom levels. At the lowest zoom level, one 256x256 tile covers the entire world.

Each zoom level increase quadruples the number of map tiles:

<div style="margin-left:3rem">
    <img src="./images/zoom-level-increases.png" alt="zoom-level-increases" width="500" />
</div>

One optimization: don't send the full image over the network. Represent tiles as vectors (paths and polygons) and let the client render them dynamically.

This saves a lot of bandwidth.

#### Navigation service

Finds the fastest routes:

<div style="margin-left:3rem">
    <img src="./images/navigation-service.png" alt="navigation-service" width="500" />
</div>

Going through each component of this sub-system.

First, the geocoding service resolves an address to a lat/long pair.

Example request:

```
https://maps.googleapis.com/maps/api/geocode/json?address=1600+Amphitheatre+Parkway,+Mountain+View,+CA
```

Example response:

```json
{
   "results" : [
      {
         "formatted_address" : "1600 Amphitheatre Parkway, Mountain View, CA 94043, USA",
         "geometry" : {
            "location" : {
               "lat" : 37.4224764,
               "lng" : -122.0842499
            },
            "location_type" : "ROOFTOP",
            "viewport" : {
               "northeast" : {
                  "lat" : 37.4238253802915,
                  "lng" : -122.0829009197085
               },
               "southwest" : {
                  "lat" : 37.4211274197085,
                  "lng" : -122.0855988802915
               }
            }
         },
         "place_id" : "ChIJ2eUgeAK6j4ARbn5u_wAGqWA",
         "plus_code": {
            "compound_code": "CWC8+W5 Mountain View, California, United States",
            "global_code": "849VCWC8+W5"
         },
         "types" : [ "street_address" ]
      }
   ],
   "status" : "OK"
}
```

The route planner service computes a suggested route, optimized for travel time under current traffic conditions.

The shortest-path service runs a variation of A* against the routing tiles in object storage to compute an optimal path:
 * It receives the source/destination pairs, converts them to lat/long pairs, and derives geohashes from those to find the routing tiles
 * The algorithm starts at the initial routing tile and traverses it until it finds a good enough path to the destination tile

<div style="margin-left:3rem">
    <img src="./images/shortest-path-service.png" alt="shortest-path-service" width="500" />
</div>

The route planner calls the ETA service to get an estimated time. It uses machine learning models that predict ETA from traffic data.

The ranker service ranks the possible paths using filters the user passes in, ie flags to avoid toll roads or freeways.

The updater service asynchronously updates some of the important databases to keep them current.

#### Improvement - adaptive ETA and rerouting

One improvement: adaptively update in-flight routes as new traffic data comes in.

One way: store the users who are currently navigating a route in the database, along with all the tiles they're supposed to pass through.

Data might look like this:

```
user_1: r_1, r_2, r_3, …, r_k
user_2: r_4, r_6, r_9, …, r_n
user_3: r_2, r_8, r_9, …, r_m
...
user_n: r_2, r_10, r21, ..., r_l
```

If a traffic accident happens on some tile, we can find all users whose path goes through that tile and re-route them.

To cut down the number of tiles stored, we can store just the origin routing tile and several routing tiles at different resolution levels until the destination tile is included:

```
user_1, r_1, super(r_1), super(super(r_1)), ...
```

<div style="margin-left:3rem">
    <img src="./images/adaptive-eta-data-storage.png" alt="adaptive-eta-data-storage" width="500" />
</div>

With this, we only check whether a user's final tile includes the accident tile to know if the user is affected.

We can also track all possible routes for a navigating user and notify them if a faster re-route is available.

#### Delivery protocols

Options for pushing data from the server to clients:
 * Mobile push notifications don't work: the payload is limited, and they aren't available for web apps
 * WebSocket is generally better than long-polling because it uses less compute on servers
 * Server-sent events (SSE) also work, but web sockets are preferred since they support bi-directional communication, which can help with eg a last-mile delivery feature

---

## Step 4: Wrap Up

Final design:

<div style="margin-left:3rem">
    <img src="./images/final-design.png" alt="final-design" width="500" />
</div>

One more feature we could add is multi-stop navigation, which could be sold to enterprise customers such as Uber or Lyft to find the best path for visiting a set of locations.
