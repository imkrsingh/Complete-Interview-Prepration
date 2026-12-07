# RF1. What is Redis and why is it so fast

**Interview Answer (Simple):**
Redis is an open-source, in-memory key-value data store used for caching, sessions, rate limiting, and queues. It is super fast because it keeps data in RAM instead of reading from disk on every request. It also uses a single-threaded event loop with non-blocking I/O, so there is no lock or context-switching overhead. Most commands take under a millisecond.

**Key Points:**
- **In-memory storage:** Data lives in RAM, which is orders of magnitude faster than SSD or HDD.
- **Single-threaded event loop:** Avoids CPU context switching and thread locking issues.
- **Simple data structures:** Optimized C structures (Strings, Hashes, Lists, Sets) keep operations O(1) or O(log N).
- **Non-blocking I/O multiplexing:** Handles thousands of concurrent client connections efficiently.

**Example:**
```js
const Redis = require('ioredis');
const redis = new Redis();

await redis.set('user:1', 'Harsh', 'EX', 60);
const name = await redis.get('user:1'); // 'Harsh' in < 1ms
```

**Hindi Summary:**
Redis ek in-memory key-value database hai jo data ko disk ke bajaye RAM me rakhta hai.
Single-threaded event loop aur non-blocking I/O ki wajah se isme thread locking nahi hoti, isliye response sub-millisecond me milta hai.
