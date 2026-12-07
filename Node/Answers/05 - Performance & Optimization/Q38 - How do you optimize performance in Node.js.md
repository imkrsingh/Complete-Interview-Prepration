# Q38. How do you optimize performance in Node.js?

**Interview Answer (Simple):**
To optimize Node.js, I first measure where the slowdown actually is instead of guessing. The most important rule is never blocking the event loop, so I avoid synchronous functions and move heavy CPU work to Worker Threads or queues. Then I use all CPU cores via PM2 clustering, cache frequent data in Redis, and add database indexes. I also enable response compression and run independent tasks in parallel using `Promise.all`.

**Key Points:**
- **Don't block the event loop:** Avoid `readFileSync` or big loops; offload CPU-heavy work to `worker_threads` or queues.
- **Use all CPU cores:** Scale across cores using Node `cluster` or `pm2 start app.js -i max`.
- **Cache & optimize DB:** Store hot reads in Redis, add DB indexes, and use `.lean()` in Mongoose.
- **Parallelize & compress:** Use `Promise.all()` for independent async calls, paginate lists, and enable `compression()`.
- **Profile first:** Find real bottlenecks with `--inspect`, `clinic.js`, or APM tools before changing code.

**Example:**
```js
// Run independent async calls in parallel instead of waiting one by one
const [user, orders] = await Promise.all([getUser(id), getOrders(id)]);
```

**Hindi Summary:**
Node fast rakhne ke liye pehle profiling se slow hissa dhundo aur event loop ko kabhi sync code se block mat karo.
PM2 cluster se saare CPU cores use karo, Redis caching aur DB indexes lagao, aur compression + pagination use karo.
Independent async calls ko ek-ek karke nahi, `Promise.all()` se parallel chalao.
