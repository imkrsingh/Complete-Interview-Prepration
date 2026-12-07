# BS05. Handling 10,000 Concurrent Requests or Traffic Spike

**Interview Answer (Simple):**
First, I put a Load Balancer in front of multiple Node.js instances so traffic spreads evenly across servers with auto-scaling. Second, I cache frequent read responses in Redis or a CDN so most requests do not hit the database. Third, I push heavy tasks like emails, PDFs, or video processing to a background queue like BullMQ or RabbitMQ. Finally, I add rate limiting and DB connection pooling so the database does not crash under load.

**Key Points:**
- Run multiple instances behind a Load Balancer with auto-scaling.
- Cache hot data in Redis/CDN to cut database load.
- Move heavy/slow work to async message queues (BullMQ, SQS).
- Add rate limiting, timeouts, and DB connection pooling.

**Example:**
```js
// Fast API: push heavy work to queue and respond immediately
app.post("/generate-report", async (req, res) => {
  await reportQueue.add("export", { userId: req.user.id });
  res.status(202).json({ message: "Report is being prepared" });
});
```

**Hindi Summary:**
Traffic spike handle karne ke liye Load Balancer + multiple instances aur Redis caching use karte hain.
Heavy kaam queue mein bhej dete hain aur rate limiting lagate hain taaki DB overload na ho.
