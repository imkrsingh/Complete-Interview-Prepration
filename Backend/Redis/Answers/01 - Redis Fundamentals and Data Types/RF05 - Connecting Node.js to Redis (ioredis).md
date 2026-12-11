# RF5. Connecting Node.js to Redis (ioredis)

**Interview Answer (Simple):**
In Node.js, `ioredis` is a popular, production-ready Redis client that supports promises, async/await, clustering, and automatic reconnection. You create a single shared client instance when your app starts and reuse it across routes and services. Always attach an `error` listener so transient network issues don't crash your Node process.

**Key Points:**
- **Single shared instance:** Reuse one `Redis` connection across the app instead of connecting per request.
- **Built-in resilience:** `ioredis` automatically reconnects and queues commands during brief drops.
- **JSON handling:** Redis stores strings, so `JSON.stringify` on write and `JSON.parse` on read.
- **Error listener:** Always handle `redis.on('error', ...)` to avoid unhandled error crashes.

**Example:**
```js
const Redis = require('ioredis');
const redis = new Redis({ host: '127.0.0.1', port: 6379 });

redis.on('error', (err) => console.error('Redis error:', err));

await redis.set('app:status', 'ok', 'EX', 30);
const status = await redis.get('app:status');
```

**Hindi Summary:**
Node.js me Redis se connect karne ke liye `ioredis` use karte hain jo async/await, auto-reconnect aur cluster support deta hai.
Poore app me ek hi shared Redis instance banana chahiye aur `error` event handle karna zaroori hai.
