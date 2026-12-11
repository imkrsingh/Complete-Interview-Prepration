# P3. How do you handle a large number of concurrent requests?

**Interview Answer (Simple):**
Node.js handles many concurrent requests naturally because its event loop is non-blocking, as long as we avoid slow synchronous code. Under heavy traffic, I run the app in PM2 cluster mode across all CPU cores and place a load balancer in front of multiple server instances. I also use Redis caching to reduce database load, configure database connection pooling, and push sudden write spikes into a message queue. To protect the server from overload, I add rate limiting and request size limits.

**Key Points:**
- Keep code async so one slow request never freezes other users.
- Scale across CPU cores with PM2 cluster mode and multiple servers behind a load balancer.
- Use Redis caching so most read requests do not hit the database.
- Set database connection pool limits (`maxPoolSize`) and use queues for heavy tasks.
- Protect APIs with rate limiting, timeouts, and body size limits.

**Example:**
```js
await jobQueue.add('send-email', req.body);
res.status(202).json({ message: 'Request queued' });
```

**Hindi Summary:**
Zyada traffic handle karne ke liye event loop ko block mat hone do aur PM2 cluster + load balancer se multiple instances chalao.
Redis caching se database ka load kam karo, connection pooling set karo, aur heavy kaam queue mein bhejo.
Server ko safe rakhne ke liye rate limiting aur request size limits zaroor lagao.
