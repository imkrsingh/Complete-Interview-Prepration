# RS4. Redis Best Practices and Common Pitfalls (KEYS vs SCAN, Big Keys)

**Interview Answer (Simple):**
Because Redis is single-threaded, any slow command blocks all other clients. Never run `KEYS *` in production—use `SCAN` instead so Redis iterates in small non-blocking batches. Also avoid "Big Keys" (huge strings or million-item hashes/lists), always set TTLs on cache keys, and configure a `maxmemory-policy` so Redis doesn't crash when RAM fills up.

**Key Points:**
- **`SCAN` over `KEYS *`:** `KEYS *` freezes Redis on large datasets; `SCAN` is cursor-based and non-blocking.
- **Avoid Big Keys:** Large values (>100KB) or huge collections cause latency spikes during reads, deletes (`UNLINK` helps), and replication.
- **Always set TTLs:** Prevent unbounded memory growth from forgotten keys.
- **Use Key Prefixes & Connection Reuse:** Name keys clearly (`user:42:profile`) and reuse one `ioredis` client.

**Example:**
```js
// Non-blocking scan + UNLINK (async delete in background)
const stream = redis.scanStream({ match: 'temp:*', count: 100 });
stream.on('data', (keys) => {
  if (keys.length) redis.unlink(keys); // Async free without blocking
});
```

**Hindi Summary:**
Redis single-threaded hai, isliye production me kabhi `KEYS *` mat chalao—hamesha non-blocking `SCAN` use karo.
Big keys aur bina TTL wali keys se bacho, aur bade keys delete karne ke liye `DEL` ke bajaye async `UNLINK` use karo.
