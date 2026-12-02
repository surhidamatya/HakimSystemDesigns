# Chapter 8: Design a URL Shortener

## Introduction
Design of a URL shortening service like TinyURL. Three goals: **URL shortening**, **redirecting**, and **high scalability** for large traffic.

### Requirements
- Short URLs must be **unique** and as **short as possible**.
- 100 million URL generations per day, supported for 10 years.
- Reads are heavy: 10:1 read-to-write ratio.
- 365 billion records over 10 years, about **36.5 TB** of storage (365 billion × 100 bytes).

---

## Step 1: High-Level Design

### API Endpoints
1. **URL Shortening:**  
   - Endpoint: `POST api/v1/data/shorten`  
   - Parameters: `{longUrl: longURLString}`  
   - Returns: `shortURL`

2. **URL Redirecting:**  
   - Endpoint: `GET api/v1/shortUrl`  
   - Returns: `longURL` for redirection.

    <p align="center">
    <img src="./images/url-redirection.png" alt="URL Redirection" width="600">
    </p>

### URL Redirection
- **301 Redirect:** Tells the client the URL has moved "permanently" to the long URL. The browser caches the response, so later requests for the same short URL never reach the shortening service.
- **302 Redirect:** Temporary. Better when you want analytics such as click tracking, since every request still hits the service.

### URL Shortening
<p align="center">
    <img src="./images/url-shortening.png" alt="URL Shortening" width="400">
</p>

- A **hash function** maps each long URL to a short one.
- The hash function needs two properties:
    - Each longURL hashes to exactly one hashValue.
    - Each hashValue maps back to its longURL.
    

---

## Step 2: Deep Dive into Design

### Data Model
Store `<shortURL, longURL>` mappings in a relational database to save memory. The table has:
- `id` (primary key),
- `shortURL`,
- `longURL`.

    <img src="./images/table-schema.png" alt="Table Schema" width="300">

### Hash Function
#### 1. Base 62 Conversion:
- Uses the characters `[0-9, a-z, A-Z]`, so **62 possible characters**.
- Base conversion is a common approach for URL shorteners.
- Give each short URL a unique ID, then convert the ID to base 62 to get the short URL.
- A 7-character hash covers about **3.5 trillion URLs**, more than the 365 billion needed.

**Example:**  
ID `2009215674938` in base 62:
- `2009215674938` → `zn9edcu`.

#### 2. Hash + Collision Resolution:
- Hash functions like CRC32, MD5, or SHA-1.

    <img src="./images/hash-function.png" alt="Hash Function" width="500">

- One option is to take the first 7 characters of the hash value. This can collide.
- To resolve a collision, append a predefined string and hash again, repeating until there's no collision. It works but gets expensive.
- **Bloom filters** make the collision check cheaper.

    <p align="center">
    <img src="./images/url-lookup.png" alt="URL Lookup" width="500">
    </p>

### Comparison

-  **Hash + Collision Resolution:**
    - Fixed short URL length
    - No unique ID generator needed
    - Collisions are possible and need resolving
    - Can't guess the next available short URL, because it doesn't depend on an ID

- **Base 62 Conversion**
    - Length isn't fixed; it grows with the ID
    - Needs a unique ID generator
    - No collisions
    - Easy to guess the next short URL when the ID goes up by 1 (can be a security concern)


---

### URL Shortening Flow

<p align="center">
    <img src="./images/url-shortening-flow.png" alt="URL Shortening" width="500">
</p>

1. Check whether `longURL` is already in the database.
2. If it is, return the existing `shortURL`.
3. If not:
   - Generate a unique ID with a **distributed ID generator**.
   - Convert the ID to `shortURL` using base 62.
   - Store the `<id, shortURL, longURL>` mapping in the database.



---

### URL Redirecting Flow
<p align="center">
    <img src="./images/url-redirecting-flow.png" alt="URL Shortening" width="600">
</p>

1. User clicks a `shortURL`.
2. Look up the `<shortURL, longURL>` mapping:
   - Check the **cache** first.
   - On a miss, query the database.
3. Redirect the user to `longURL`.


---

## Additional Considerations
### Rate Limiter
- Limit requests per IP to prevent abuse.

### Scalability
1. **Web Tier:** Stateless, so add or remove web servers as needed.
2. **Database Tier:** Replication and sharding.

### Analytics
- Collect click rates, source, and timestamps.

### High Availability and Reliability
- Database replication and fault-tolerant design.

