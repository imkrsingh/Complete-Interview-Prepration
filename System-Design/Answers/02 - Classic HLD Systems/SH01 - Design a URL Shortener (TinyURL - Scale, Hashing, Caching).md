# SH01. Design a URL Shortener (TinyURL - Scale, Hashing, Caching)

**Interview Answer (Simple):**
A URL Shortener (`bit.ly` / `tinyurl`) is a **read-heavy** system (often 100:1 reads vs writes).
- **Short Code Generation:** A 7-character **Base62** string (`[a-zA-Z0-9]`) gives $62^7 \approx 3.5$ trillion unique URLs. To avoid hash collisions without DB round-trips, use an auto-incrementing **Snowflake / Range-based ID generator** (e.g., Zookeeper/Redis counter range per server) and Base62-encode that integer ID.
- **Reads (`GET /:code`):** Check **Redis** first (caches top 20% hot URLs); on miss, query sharded PostgreSQL/DynamoDB, populate Redis, and return **`302 Found`** (temporary redirect if you want click analytics) or **`301`** (browser caches permanently).

**Key Points:**
- **Capacity Math:** 100M new URLs/month (~40 writes/sec) -> 4,000 reads/sec; 5 years = 6B rows (~3 TB).
- **301 vs 302:** `301` reduces server load (browser caches); `302` hits your server every time so you can track click analytics.
- **Analytics:** Push click events to **Kafka** asynchronously so redirects stay < 10ms.

**Example:**
```text
POST /shorten -> Counter ID (1000001) -> Base62 ("4c92") -> Save DB -> return bit.ly/4c92
GET /4c92     -> Redis Cache Hit? -> [Yes: 302 Redirect + async Kafka click log]
```

**Hindi Summary:**
URL Shortener ek **read-heavy** system hai. Collision-free short code ke liye unique Counter ID ko **Base62** (7 chars = 3.5 trillion combinations) mein encode karte hain. Reads ke liye Redis cache + `302` redirect (analytics ke liye) aur async Kafka clicks use karte hain.
