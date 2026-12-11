# RF2. Common Redis Data Types (String, Hash, List, Set, Sorted Set)

**Interview Answer (Simple):**
Redis is not just a plain key-value store; its values can be rich data structures. Strings store text, JSON, or numbers, while Hashes store field-value pairs like a small object. Lists are ordered collections for queues, Sets store unique unordered items, and Sorted Sets store unique items ranked by a numeric score.

**Key Points:**
- **String:** Text, JSON, or counters (`INCR`, `DECR`) for caching and rate limiting.
- **Hash:** Field-value map (`HSET`, `HGET`) ideal for user profiles or session objects.
- **List:** Doubly linked list (`LPUSH`, `RPOP`) used for simple queues or recent feeds.
- **Set:** Unique unordered values (`SADD`, `SISMEMBER`) for tags or online users.
- **Sorted Set (ZSet):** Unique values with a score (`ZADD`, `ZREVRANGE`) for leaderboards.

**Example:**
```redis
SET counter 10
HSET user:1 name "Harsh" role "dev"
LPUSH jobs "send-email"
SADD tags "node" "redis"
ZADD leaderboard 500 "player1"
```

**Hindi Summary:**
Redis me sirf plain text nahi, balki String, Hash, List, Set aur Sorted Set jaise data types hote hain.
Objects ke liye Hash, queues ke liye List, unique items ke liye Set aur ranking/leaderboard ke liye Sorted Set use hota hai.
