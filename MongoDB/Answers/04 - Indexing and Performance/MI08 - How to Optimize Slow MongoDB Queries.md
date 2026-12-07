# MI8. How to Optimize Slow MongoDB Queries

**Interview Answer (Simple):**
To fix a slow MongoDB query, I first run `.explain("executionStats")` to find out if it is doing a `COLLSCAN` or an in-memory sort. Then I add a proper compound index following the ESR rule, and use projections so we only return the fields the client actually needs. I also replace deep `skip()` pagination with cursor pagination, use `.lean()` in Mongoose to skip heavy hydration, and check `$match` placement in aggregations.

**Key Points:**
- Run `explain("executionStats")` to spot `COLLSCAN` and high `totalDocsExamined`.
- Add indexes following the **ESR rule** (Equality, Sort, Range).
- Use **projections** (`{ name: 1 }`) and Mongoose `.lean()` for read-only queries.
- Put `$match` and `$limit` early in aggregation pipelines.
- Use cursor pagination instead of large `.skip()` values.

**Example:**
```js
// Optimized Mongoose read: indexed filter + projection + .lean()
const users = await User.find({ active: true })
  .select("name email")
  .sort({ createdAt: -1 })
  .limit(20)
  .lean();
```

**Hindi Summary:**
Slow query fix karne ke liye sabse pehle `explain("executionStats")` se `COLLSCAN` check karte hain aur ESR rule se sahi index lagate hain.
Saath hi sirf zaroori fields project karte hain, Mongoose mein `.lean()` use karte hain, aur `skip()` ki jagah cursor pagination apnate hain.
