# FS07. Real-time Chat or Notification across multiple Node servers

**Interview Answer (Simple):**
A single Node server keeps WebSocket connections in its own RAM, so if User A is on Server 1 and User B is on Server 2, Server 1 cannot directly emit a message to User B. To solve this, we connect all Node servers to a central Redis Pub/Sub using `@socket.io/redis-adapter`. When Server 1 emits an event, Redis broadcasts it to all other Node servers so Server 2 delivers it to User B.

**Key Points:**
- In-memory WebSocket state doesn't work behind a load balancer with multiple Node instances.
- Redis Pub/Sub acts as a message bus syncing events across all servers in milliseconds.
- Enable sticky sessions on the load balancer for the initial Socket.IO HTTP handshake if using polling fallback.
- Store online user-to-socket mappings in Redis (not a local JS `Map`) if you need presence status.

**Example:**
```js
import { createAdapter } from '@socket.io/redis-adapter';
import { createClient } from 'redis';

const pub = createClient({ url: process.env.REDIS_URL });
const sub = pub.duplicate();
await Promise.all([pub.connect(), sub.connect()]);
io.adapter(createAdapter(pub, sub));
```

**Hindi Summary:**
Multiple Node servers hone par har server ke paas apne alag WebSocket connections hote hain, isliye ek server dusre ke user ko message nahi bhej pata.
Solution ke liye Redis Pub/Sub (`@socket.io/redis-adapter`) use karte hain jo saare servers ko sync me rakhta hai.
