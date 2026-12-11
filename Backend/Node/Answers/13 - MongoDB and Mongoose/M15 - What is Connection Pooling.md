# M15. What is Connection Pooling?

**Interview Answer (Simple):**
Connection pooling keeps a pool of pre-opened, reusable MongoDB connections ready inside your Node.js app.
Opening a brand-new database connection on every HTTP request is very slow because of TCP, TLS, and auth handshakes.
With a pool, each query simply borrows an idle connection, runs the query, and returns it to the pool right away.
This reduces latency, saves CPU, and prevents your app from overloading MongoDB with too many open sockets.

**Key Points:**
- Connect **once at app startup** — never call `mongoose.connect()` inside a route handler.
- Set `maxPoolSize` (default `100`) to cap connections per Node process, and `minPoolSize` to keep warm sockets ready.
- If all connections are busy, incoming queries wait briefly in a queue until one frees up.
- In **cluster/PM2 mode** or **serverless**, keep `maxPoolSize` smaller because every worker/instance opens its own pool.

**Example:**
```js
await mongoose.connect(process.env.MONGO_URI, {
  maxPoolSize: 20,
  minPoolSize: 5,
  serverSelectionTimeoutMS: 5000
});
```

**Hindi Summary:**
Connection pooling pehle se open reusable database connections ka ek group maintain karta hai taaki har request par naya connection na banana pade.
Isse response fast hota hai aur DB overload nahi hota — hamesha app startup par ek baar connect karein.
