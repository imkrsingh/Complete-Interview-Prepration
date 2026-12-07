# PR8. How do you optimize slow APIs?

**Interview Answer (Simple):**
In my project, whenever an API is slow, we first measure where the time goes using request duration logs and MongoDB `.explain()`.
Most slow APIs come from missing indexes, returning huge payloads, or running N+1 queries inside loops.
We fix those by adding compound indexes, using `.select()`, `.lean()`, and pagination, and batching calls with `$in` or `Promise.all()`.
For frequent read endpoints, we cache results in Redis and move slow tasks like emails or PDFs to background queues.

**Key Points:**
- **Measure First:** Use timing logs and `.explain('executionStats')` to spot full collection scans.
- **Index & Lean:** Add compound indexes and use `.lean()` + `.select()` + pagination on reads.
- **Stop N+1 Loops:** Replace queries inside loops with `$lookup`, `$in`, or `Promise.all()`.
- **Cache & Offload:** Use Redis for hot reads and BullMQ queues for emails or heavy reports.

**Example:**
```js
const orders = await Order.find({ userId })
  .select('orderNumber total status createdAt')
  .sort({ createdAt: -1 }).limit(20).lean();
```

**Hindi Summary:**
Slow API ko sudharne ke liye pehle timing logs aur `.explain()` se asli bottleneck check karte hain.
Phir MongoDB compound indexes lagate hain, `.lean()`, `.select()` aur pagination se response chhota karte hain, aur N+1 loops hatate hain.
Baar-baar padhe jaane wale data par Redis cache lagate hain aur email/PDF jaise slow kaam background queue mein bhejte hain.
