# MIQ6. Debugging a Slow MongoDB Query in Interview

**Interview Answer (Simple):**
When a MongoDB query is slow, I first run `.explain("executionStats")` on it to see how MongoDB executes it. I check if the query is doing a `COLLSCAN` (full collection scan) instead of an `IXSCAN` (index scan), and compare `totalDocsExamined` against `nReturned`. If it examines way too many documents, I add a compound index following the ESR rule (Equality, Sort, Range) and use `.select()` projection.

**Key Points:**
- Run `.explain("executionStats")` and look at `winningPlan.stage` (`COLLSCAN` = bad, `IXSCAN` = good).
- Check `totalDocsExamined` vs `nReturned`; ideally they should be close (ratio near 1:1).
- Build compound indexes using the **ESR rule**: Equality fields first, Sort fields next, Range fields last.
- Check MongoDB slow query profiler (`db.setProfilingLevel(1, { slowms: 100 })`) and use `.lean()` + projections.

**Example:**
```js
const stats = await Order.find({ status: "paid", total: { $gt: 500 } })
  .sort({ createdAt: -1 })
  .explain("executionStats");
// Best index (ESR): { status: 1, createdAt: -1, total: 1 }
```

**Hindi Summary:**
Slow query debug karne ke liye `.explain("executionStats")` chala kar `COLLSCAN` vs `IXSCAN` aur `totalDocsExamined` check karte hain.
Phir ESR rule (Equality, Sort, Range) ke hisaab se compound index bana kar aur projection laga kar query fast karte hain.
