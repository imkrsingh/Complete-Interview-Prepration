# M14. How do you optimize MongoDB queries?

**Interview Answer (Simple):**
First, add proper indexes on the fields you filter and sort on so MongoDB avoids scanning the whole collection.
Second, use `.select()` to fetch only needed fields and `.lean()` on read queries to skip Mongoose Document overhead.
Third, avoid deep `.skip()` for pagination and use cursor pagination (like `_id < lastId`) instead.
Finally, inspect slow queries with `.explain('executionStats')` and put `$match` early in aggregation pipelines.

**Key Points:**
- Add indexes (follow **ESR**: Equality, Sort, Range) and verify `IXSCAN` using `.explain('executionStats')`.
- Combine `.select('...')` + `.lean()` on `GET` endpoints to cut payload size and memory use.
- Replace large `.skip()` with **cursor pagination** (`{ _id: { $lt: lastId } }`).
- Avoid N+1 queries inside loops (batch with `$in`) and use prefix regex (`/^amit/`) so indexes work.

**Example:**
```js
const posts = await Post.find({ _id: { $lt: lastSeenId } })
  .select('title createdAt')
  .sort({ _id: -1 })
  .limit(20)
  .lean();
```

**Hindi Summary:**
MongoDB queries fast karne ke liye sahi indexes lagayein, `.select()` + `.lean()` use karein aur `.explain()` se check karein.
Deep pagination ke liye `.skip()` ki jagah cursor (`$lt: lastId`) use karein aur aggregation mein `$match` sabse pehle rakhein.
