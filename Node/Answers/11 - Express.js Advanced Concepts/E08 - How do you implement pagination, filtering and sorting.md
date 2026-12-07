# E8. How do you implement pagination, filtering and sorting?

**Interview Answer (Simple):**
We read parameters like `page`, `limit`, `sort`, and filter fields from `req.query`.
First, we set safe defaults and cap `limit` so nobody can request too many records at once.
Then we build a whitelisted filter object, apply `.sort()`, `.skip()`, and `.limit()` on the database query, and return the data along with total pages.
For very large or fast-changing feeds, cursor-based pagination (using the last item's ID) is faster than `skip`.

**Key Points:**
- Calculate `skip = (page - 1) * limit` and clamp `limit` (e.g., max 100).
- Whitelist allowed filter and sort fields so users cannot inject unsafe queries.
- Return pagination metadata (`total`, `page`, `totalPages`) alongside `data`.
- Prefer cursor pagination (`_id > lastId`) for huge datasets instead of deep `skip`.

**Example:**
```js
const page = Math.max(1, Number(req.query.page) || 1);
const limit = Math.min(100, Number(req.query.limit) || 10);
const filter = req.query.category ? { category: req.query.category } : {};
const sort = req.query.sort === 'price' ? { price: 1 } : { createdAt: -1 };
const items = await Product.find(filter).sort(sort).skip((page - 1) * limit).limit(limit);
```

**Hindi Summary:**
`req.query` se `page`, `limit`, `sort` aur filter values lekar safe defaults lagate hain (jaise max limit 100).
Phir whitelist kiye hue fields par database mein `.sort()`, `.skip()` aur `.limit()` laga kar data aur total pages return karte hain.
Bahut bade data ke liye `skip` ki jagah cursor-based pagination (`_id > lastId`) use karna fast hota hai.
