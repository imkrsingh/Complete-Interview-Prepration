# P2. How do you improve API response time?

**Interview Answer (Simple):**
Most slow APIs are caused by slow database queries, so I start by adding proper indexes and fetching only the fields I actually need. I also avoid N+1 query loops, add pagination for large lists, and cache frequently requested data in Redis. If an endpoint makes multiple independent calls, I run them in parallel using `Promise.all()`. Finally, I move slow tasks like sending emails or generating PDFs to a background queue so the user gets an instant response.

**Key Points:**
- Add database indexes and use `.select()` + `.lean()` to keep queries fast and light.
- Avoid N+1 queries inside loops; fetch related records in one batch query (`$in`).
- Cache hot API responses in Redis and add pagination to list endpoints.
- Run independent DB or API calls in parallel using `Promise.all()`.
- Offload emails, PDFs, and notifications to a background queue (like BullMQ).

**Example:**
```js
const orders = await Order.find({ userId })
  .select('total status createdAt')
  .limit(20)
  .lean();
```

**Hindi Summary:**
API fast karne ke liye sabse pehle database queries sudharo — indexes lagao, sirf zaroori fields mango (`.select()`), aur pagination use karo.
Bar-bar mangne wala data Redis mein cache karo aur independent calls ko `Promise.all()` se parallel chalao.
Email bhejne ya PDF banane jaise slow kaam background queue mein daal do taaki user ko turant response mile.
