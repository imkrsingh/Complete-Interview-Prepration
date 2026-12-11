# P8. How do you identify a slow API?

**Interview Answer (Simple):**
To find a slow API, I first log request durations or check an APM tool like Datadog or New Relic, looking at p95 and p99 response times instead of averages. Once I know which endpoint is slow, I check where the time is spent: database, external APIs, or Node.js CPU. I run MongoDB's `.explain()` to catch missing indexes, check logs for N+1 queries or slow third-party calls, and monitor event loop delay to see if sync code is blocking the server.

**Key Points:**
- Measure per-route response times (focus on p95/p99, because averages hide slow spikes).
- Use APM tools (Datadog, New Relic, OpenTelemetry) to split time across DB vs external APIs.
- Check database slow query logs and `.explain('executionStats')` for full scans (`COLLSCAN`).
- Monitor event loop lag (`monitorEventLoopDelay`) or use `clinic doctor` to spot blocking code.
- Check payload size to see if unpaginated JSON or missing compression is slowing transfers.

**Example:**
```js
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const ms = Date.now() - start;
    if (ms > 500) console.warn(`Slow API: ${req.originalUrl} (${ms}ms)`);
  });
  next();
});
```

**Hindi Summary:**
Slow API dhundhne ke liye pehle request timing logs aur APM tools mein p95/p99 latency check karo (sirf average nahi).
Phir dekho time kahan lag raha hai: DB slow hai to `.explain()` se missing index (`COLLSCAN`) ya N+1 pakdo, ya external API timeout check karo.
Agar poora server slow ho raha hai to event loop lag ya `clinic doctor` se blocking sync code check karo.
