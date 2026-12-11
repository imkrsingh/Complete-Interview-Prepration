# MA6. Aggregation Performance Optimization Best Practices

**Interview Answer (Simple):**
To keep aggregation pipelines fast, always filter and sort as early as possible so indexes can be used. Putting `$match` and `$sort` at the very start reduces the number of documents flowing through the rest of the pipeline. Also, use `$project` early to drop heavy unused fields and keep memory usage low. Avoid unnecessary `$unwind` or `$lookup` on huge collections without supporting indexes.

**Key Points:**
- Place `$match` and `$sort` at the beginning to leverage B-tree indexes.
- Create indexes on fields used in `$match`, `$sort`, and `$lookup` (`foreignField`).
- Use `$project` or `$limit` early to shrink document size and count.
- Use `explain("executionStats")` to verify index usage and avoid full collection scans.

**Example:**
```js
db.orders.aggregate([
  { $match: { userId: ObjectId("65f1..."), status: "paid" } },
  { $sort: { createdAt: -1 } },
  { $limit: 20 },
  { $project: { amount: 1, createdAt: 1 } }
]);
```

**Hindi Summary:**
Pipeline ko fast rakhne ke liye `$match` aur `$sort` ko sabse pehle rakho taaki indexes use ho sakein.
`$project` aur `$limit` jaldi lagane se memory aur data transfer kam hota hai.
`$lookup` ke `foreignField` par index hona chahiye aur `explain()` se query check karni chahiye.
