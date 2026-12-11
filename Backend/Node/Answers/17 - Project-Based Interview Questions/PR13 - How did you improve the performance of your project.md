# PR13. How did you improve the performance of your project?

**Interview Answer (Simple):**
In my project, I improved backend performance across database queries, caching, and background jobs.
First, we checked slow endpoints with `.explain()` and added compound indexes, then switched list APIs to `.lean()`, `.select()`, and pagination.
Next, we removed N+1 loops using MongoDB aggregations and ran independent queries together with `Promise.all()`.
Finally, we added Redis caching for popular read endpoints and moved slow tasks like emails and PDF invoices into BullMQ background queues.

**Key Points:**
- **Database Indexes:** Eliminated slow collection scans by indexing filter and sort fields.
- **Lighter Queries:** Used `.lean()`, `.select()`, and pagination to cut memory and payload size.
- **Faster Execution:** Removed N+1 loops and parallelized independent awaits via `Promise.all()`.
- **Redis Caching:** Served repeated catalog and homepage reads from Redis with TTL invalidation.
- **Async Queues & Cluster:** Offloaded emails/PDFs to BullMQ and ran PM2 cluster with gzip compression.

**Hindi Summary:**
Performance improve karne ke liye humne `.explain()` check karke MongoDB compound indexes lagaye aur `.lean()`, `.select()` plus pagination use kiya.
N+1 loops hatakar aggregation aur `Promise.all()` lagaya, aur hot endpoints par Redis cache add kiya.
Email aur PDF generation jaise slow kaam BullMQ background queue mein daale taaki API response turant mile.
