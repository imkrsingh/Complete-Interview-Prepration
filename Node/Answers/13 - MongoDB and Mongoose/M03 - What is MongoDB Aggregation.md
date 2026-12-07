# M3. What is MongoDB Aggregation?

**Interview Answer (Simple):**
Aggregation is a way to process and transform data in MongoDB step by step using a pipeline.
Documents pass through stages like filtering, grouping, sorting, or joining with another collection.
Each stage takes the output of the previous stage and passes its result to the next one.
It is similar to using `WHERE`, `GROUP BY`, and `JOIN` together in SQL, and it runs directly inside the database.

**Key Points:**
- Uses `.aggregate([...stages])` where documents flow through stages in order.
- `$match` filters documents (like `WHERE`), and `$group` summarizes data (like `GROUP BY`).
- `$lookup` joins another collection, `$unwind` flattens arrays, and `$sort` / `$limit` order results.
- Best practice: put `$match` early so fewer documents enter the rest of the pipeline.

**Example:**
```js
const stats = await Order.aggregate([
  { $match: { status: 'paid' } },
  { $group: { _id: '$userId', totalSpent: { $sum: '$amount' } } },
  { $sort: { totalSpent: -1 } }
]);
```

**Hindi Summary:**
Aggregation MongoDB ka ek step-by-step pipeline hai jisme data filter, group, sort aur join hota hai.
Har stage pichle stage ka output leta hai, aur poori calculation database ke andar fast hoti hai.
