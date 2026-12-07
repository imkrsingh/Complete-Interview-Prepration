# P7. What is Redis and why is it used?

**Interview Answer (Simple):**
Redis is a very fast, open-source database that stores data in RAM instead of on disk. Because it works in memory, reads and writes happen in less than a millisecond. In Node.js applications, we mainly use Redis for caching API responses, storing shared user sessions across multiple servers, rate limiting, and running background job queues like BullMQ. It also supports automatic key expiry (TTL), which makes it ideal for temporary data like OTPs and tokens.

**Key Points:**
- In-memory key-value store, making it much faster than traditional disk databases.
- Supports useful data types like strings, hashes, lists, sets, and sorted sets.
- Used for API caching, shared sessions, rate limiting (`INCR` + `EXPIRE`), and leaderboards.
- Powers background job queues (BullMQ) and multi-server WebSocket syncing (Socket.IO adapter).
- Supports optional disk backups (RDB/AOF) and automatic key expiry (TTL).

**Example:**
```js
await redis.set('app:config', JSON.stringify(config), 'EX', 600);
const hits = await redis.incr(`rl:${req.ip}`);
if (hits === 1) await redis.expire(`rl:${req.ip}`, 60);
```

**Hindi Summary:**
Redis ek super-fast in-memory store hai jo data ko disk ke bajaye RAM mein rakhta hai aur sub-millisecond speed deta hai.
Node.js mein ye sirf caching ke liye nahi, balki shared sessions, rate limiting, OTPs (TTL ke saath), BullMQ queues aur Socket.IO sync ke liye bhi use hota hai.
Multiple servers ke beech shared data rakhne ke liye Redis sabse best choice hai.
