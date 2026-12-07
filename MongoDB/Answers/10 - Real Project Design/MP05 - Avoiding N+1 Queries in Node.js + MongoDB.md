# MP5. Avoiding N+1 Queries in Node.js + MongoDB

**Interview Answer (Simple):**
An N+1 query happens when we fetch 1 list of items (1 query) and then loop over each item to run another DB query (N queries), like fetching 50 orders and then querying the user for each order one by one. This slows down the app due to too many network round-trips. In MongoDB, we fix it by using `.populate()`, `$in` batching, or `$lookup` in an aggregation pipeline so everything loads in 1 or 2 queries.

**Key Points:**
- Never run `Model.findOne()` or `Model.findById()` inside a `for` or `map` loop.
- Use Mongoose `.populate()` (which runs one `$in` query behind the scenes) or manually collect IDs and query with `{ _id: { $in: ids } }`.
- Use `$lookup` in `aggregate()` when you need filtering or sorting on the joined collection.
- Add `.lean()` on read-only Mongoose queries to skip hydration and save memory.

**Example:**
```js
// Bad: N+1 queries inside a loop
// Good: 2 queries total using $in (or .populate("userId"))
const orders = await Order.find().limit(50).lean();
const userIds = [...new Set(orders.map(o => o.userId))];
const users = await User.find({ _id: { $in: userIds } }).lean();
```

**Hindi Summary:**
Loop ke andar DB query chalane se N+1 problem hoti hai aur app slow ho jaata hai.
Isko `.populate()`, `$in` batch query, ya aggregation `$lookup` use karke 1–2 queries me solve karte hain.
