# PR9. How do you handle multiple concurrent requests?

**Interview Answer (Simple):**
In my project, Node.js handles concurrent I/O requests through its non-blocking Event Loop, so we never run sync code like `readFileSync` in routes.
To use all CPU cores, we run multiple instances in PM2 cluster mode or Docker containers behind a load balancer, keeping state in Redis.
For database race conditions, like two users buying the last item together, we use atomic updates and MongoDB transactions instead of read-then-write checks.
We also use idempotency keys on payments and orders so double clicks or retries never create duplicate records.

**Key Points:**
- **Non-Blocking Loop:** Use async I/O, `Promise.all()`, and background workers for heavy CPU tasks.
- **Horizontal Scaling:** Run stateless workers behind a load balancer with shared Redis state.
- **Atomic Updates:** Check and update stock in one MongoDB `findOneAndUpdate` query.
- **Idempotency & Rate Limits:** Prevent duplicate orders on retries and protect the DB from traffic spikes.

**Example:**
```js
const updated = await Product.findOneAndUpdate(
  { _id: productId, stock: { $gte: qty } },
  { $inc: { stock: -qty } },
  { new: true }
);
```

**Hindi Summary:**
Node ka Event Loop concurrent I/O sambhalta hai, isliye hum kabhi sync blocking code APIs mein nahi chalate.
Multi-core scaling ke liye PM2 cluster ya load balancer ke saath stateless server aur shared Redis use karte hain.
Race conditions aur double orders rokne ke liye atomic DB updates, transactions aur idempotency keys lagate hain.
