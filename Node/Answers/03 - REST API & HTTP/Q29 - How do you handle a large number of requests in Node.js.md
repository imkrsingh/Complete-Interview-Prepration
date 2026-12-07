# Q29. How do you handle a large number of requests in Node.js?

**Interview Answer (Simple):**
Node.js handles many requests naturally because its event loop doesn't wait idly while databases or APIs respond. For really heavy traffic, we first avoid blocking the event loop with synchronous code or heavy calculations. Then we run multiple Node processes across all CPU cores using PM2 or clustering behind a load balancer. We also cache hot data in Redis, optimize database queries, and move slow work like emails into background queues.

**Key Points:**
- **Keep the event loop free:** Never use sync methods like `readFileSync`; move heavy CPU work to Worker Threads.
- **Use all CPU cores:** Run one Node process per core using `cluster` or `pm2 start app.js -i max`.
- **Load balancer & scaling:** Put Nginx or a cloud load balancer in front of multiple server instances.
- **Cache & optimize DB:** Store frequent reads in Redis, add database indexes, and reuse DB connections (pooling).
- **Queues & rate limits:** Offload emails or PDFs to a queue (like BullMQ) and add rate limiting for traffic spikes.

**Example:**
```js
// Respond fast and process heavy work (like emails) in a background queue
await emailQueue.add('welcome', { userId: user.id });
res.status(202).json({ message: 'Request accepted' });
```

**Hindi Summary:**
Node ki non-blocking event loop ek saath bahut requests handle kar leti hai, bas event loop ko sync code se block mat karo.
Heavy traffic ke liye PM2 cluster se saare CPU cores use karo, load balancer lagao aur Redis caching karo.
DB mein indexes aur connection pooling rakho, aur email/PDF jaise slow kaam background queue mein daal do.
