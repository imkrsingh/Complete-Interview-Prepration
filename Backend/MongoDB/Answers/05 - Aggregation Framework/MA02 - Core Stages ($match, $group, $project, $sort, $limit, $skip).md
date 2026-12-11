# MA2. Core Stages ($match, $group, $project, $sort, $limit, $skip)

**Interview Answer (Simple):**
These six stages are the building blocks of almost every MongoDB aggregation pipeline. `$match` filters documents like a `WHERE` clause, and `$group` combines documents to calculate sums, counts, or averages. `$project` chooses or renames fields in the output. Finally, `$sort`, `$skip`, and `$limit` order the results and handle pagination.

**Key Points:**
- `$match`: Filters documents early so fewer records enter later stages.
- `$group`: Groups documents by `_id` and runs accumulators like `$sum`, `$avg`, `$count`.
- `$project`: Includes (`1`), excludes (`0`), or creates computed fields.
- `$sort`, `$skip`, `$limit`: Orders documents (`1` asc, `-1` desc) and paginates results.

**Example:**
```js
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $group: { _id: "$category", revenue: { $sum: "$price" } } },
  { $project: { category: "$_id", revenue: 1, _id: 0 } },
  { $sort: { revenue: -1 } },
  { $skip: 0 }, { $limit: 5 }
]);
```

**Hindi Summary:**
`$match` data filter karta hai aur `$group` unhe group karke sum ya count nikalta hai.
`$project` se hum decide karte hain ki output mein kaunse fields dikhenge.
`$sort`, `$skip`, aur `$limit` results ko order aur paginate karne ke kaam aate hain.
