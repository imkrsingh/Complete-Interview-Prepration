# Q40. How do you handle a large number of concurrent requests?

**Interview Answer (Simple):**
Node.js handles high concurrency well because its event loop keeps serving other users while waiting on database or network calls. At massive scale, we run multiple stateless Node copies across all CPU cores behind a load balancer. We protect the database by reusing connections with pooling, caching hot data in Redis, and moving heavy jobs into background queues. We also stream large files and add rate limiting so traffic spikes never overload the server.

**Key Points:**
- **Cluster & load balancer:** Run one Node process per core (PM2/cluster) and split traffic with Nginx or a cloud load balancer.
- **Stateless horizontal scaling:** Keep sessions and cache in Redis so you can add more server instances anytime.
- **DB connection pooling:** Reuse a fixed pool of DB connections (`maxPoolSize`) instead of opening a new one per request.
- **Queues & streaming:** Offload slow tasks to BullMQ and stream large exports instead of loading everything in memory.
- **Backpressure & limits:** Apply rate limiting, body size limits, and return `503 Service Unavailable` when overloaded.

**Example:**
```js
// Reuse DB connections & protect server from traffic bursts
await mongoose.connect(uri, { maxPoolSize: 50 });
app.use(rateLimit({ windowMs: 60_000, max: 300 }));
```

**Hindi Summary:**
Node ki event loop concurrency free mein deti hai, par bade scale par stateless servers ko PM2 cluster aur load balancer ke peeche chalana padta hai.
Database bachane ke liye connection pooling aur Redis caching use karo, aur heavy kaam queues ya streams se handle karo.
Traffic spike se bachne ke liye rate limiting aur payload limits zaroor lagao.
