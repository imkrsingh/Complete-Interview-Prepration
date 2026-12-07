# Q39. How do you improve API performance?

**Interview Answer (Simple):**
To speed up an API, I focus on doing less database work and sending smaller responses. First, I add database indexes, select only needed fields, and fix N+1 queries—where code accidentally runs a separate query inside a loop. Next, I cache repeated reads in Redis, run independent calls in parallel with `Promise.all`, and paginate large lists. Finally, I enable response compression and move slow jobs like sending emails to a background queue.

**Key Points:**
- **Redis caching:** Store frequently requested data in Redis with a short expiry so the DB is not hit every time.
- **Database tuning:** Add indexes on filtered fields, use `.select()` and `.lean()`, and reuse DB connections (pooling).
- **Fix N+1 queries:** Fetch related records in one batch (`$in` or aggregation) instead of querying inside a `for` loop.
- **Smaller payloads:** Always paginate lists, enable `compression()` (gzip/brotli), and drop unused JSON fields.
- **Async speed:** Run independent calls in parallel (`Promise.all`) and offload emails/PDFs to a queue (`202 Accepted`).

**Example:**
```js
const cached = await redis.get('users:top');
if (cached) return JSON.parse(cached);
const users = await User.find().select('name email').lean();
await redis.set('users:top', JSON.stringify(users), 'EX', 60);
```

**Hindi Summary:**
API fast karne ke liye DB par load kam karo: indexes lagao, sirf zaruri fields `.select()` karo aur loop mein queries (N+1) mat chalao.
Bar-bar mangi jaane wali data ko Redis mein cache karo, pagination + compression lagao aur `Promise.all` use karo.
Email ya PDF jaise heavy kaam background queue mein bhej kar API se turant response de do.
