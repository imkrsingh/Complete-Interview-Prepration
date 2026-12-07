# RP1. Redis Pub-Sub Explained (and Socket.IO Redis Adapter)

**Interview Answer (Simple):**
Redis Pub/Sub is a fire-and-forget messaging pattern where publishers send messages to a channel and all currently connected subscribers receive them in real time. In Node.js, it is commonly used with the Socket.IO Redis Adapter so multiple backend servers can broadcast WebSocket events to users connected on different instances.

**Key Points:**
- **Fire-and-forget:** Messages are not persisted—if a subscriber is offline, it misses the message.
- **Separate connections:** A Redis client in `SUBSCRIBE` mode cannot run normal commands like `GET`/`SET`.
- **Socket.IO Scaling:** `@socket.io/redis-adapter` syncs rooms and broadcasts across multiple Node processes.
- **Low latency:** Great for live chat, notifications, and real-time dashboards where history isn't needed.

**Example:**
```js
const pub = new Redis();
const sub = new Redis();

await sub.subscribe('chat:room1');
sub.on('message', (channel, msg) => console.log(channel, msg));
await pub.publish('chat:room1', 'Hello everyone!');
```

**Hindi Summary:**
Redis Pub/Sub ek fire-and-forget system hai jisme publisher channel par message bhejta hai aur saare active subscribers ko turant mil jata hai.
Multiple Node servers par Socket.IO events sync karne ke liye Socket.IO Redis Adapter isi Pub/Sub ko use karta hai.
