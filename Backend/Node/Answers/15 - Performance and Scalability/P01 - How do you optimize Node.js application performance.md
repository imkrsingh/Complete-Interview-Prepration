# P1. How do you optimize Node.js application performance?

**Interview Answer (Simple):**
To optimize a Node.js app, I first measure where it is slow instead of guessing. Then I keep the event loop free by avoiding sync functions and moving heavy CPU work to Worker Threads or background queues. Next, I optimize database queries with indexes, use Redis for caching, and run independent async calls in parallel with `Promise.all()`. Finally, I use PM2 cluster mode to utilize all CPU cores and enable response compression.

**Key Points:**
- Never block the event loop (avoid `*Sync` methods and heavy loops on the main thread).
- Optimize database queries using indexes, `.select()`, and `.lean()`.
- Cache repeated data in Redis and compress API responses with gzip.
- Run independent async calls together using `Promise.all()`.
- Use all CPU cores with PM2 cluster mode (`pm2 start app.js -i max`).

**Example:**
```js
const [user, orders] = await Promise.all([
  User.findById(id).lean(),
  Order.find({ userId: id }).lean(),
]);
```

**Hindi Summary:**
Node.js app ko fast banane ke liye pehle measure karo ki app kahan slow hai, phir event loop ko free rakho (sync calls mat use karo).
Database mein indexes aur `.lean()` lagao, repeated data ko Redis mein cache karo, aur `Promise.all()` se async kaam ek saath chalao.
Saare CPU cores use karne ke liye PM2 cluster mode lagao aur heavy kaam Worker Threads ya queue mein bhejo.
