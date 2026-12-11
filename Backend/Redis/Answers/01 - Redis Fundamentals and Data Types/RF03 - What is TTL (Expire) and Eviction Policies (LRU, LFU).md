# RF3. What is TTL (Expire) and Eviction Policies (LRU, LFU)

**Interview Answer (Simple):**
TTL (Time To Live) sets an automatic expiry time on a key so Redis deletes it after a given number of seconds. Because RAM is limited, Redis also uses eviction policies when memory hits `maxmemory`. With LRU it removes the least recently used keys, and with LFU it removes the least frequently used keys.

**Key Points:**
- **TTL (`EX` / `EXPIRE`):** Automatically cleans up temporary data like OTPs, sessions, and stale cache.
- **`noeviction`:** Default mode; returns an error on writes when memory is full.
- **`allkeys-lru`:** Removes the oldest accessed keys first—great for general caching.
- **`allkeys-lfu`:** Removes keys accessed the fewest times—keeps hot keys safe.

**Example:**
```redis
SET otp:9999 "482910" EX 300
TTL otp:9999          # returns remaining seconds (e.g. 298)
CONFIG SET maxmemory 256mb
CONFIG SET maxmemory-policy allkeys-lru
```

**Hindi Summary:**
TTL kisi key ki expiry time set karta hai taaki purana data apne aap delete ho jaye.
Jab RAM full ho jati hai, tab Redis eviction policy (jaise LRU ya LFU) se kam use hone wali keys ko hata kar jagah banata hai.
