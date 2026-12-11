# MI6. Using explain('executionStats') (COLLSCAN vs IXSCAN)

**Interview Answer (Simple):**
We use `.explain("executionStats")` to see exactly how MongoDB runs a query and why it might be slow. It shows whether MongoDB did a `COLLSCAN` (scanning every document, which is bad) or an `IXSCAN` (using an index, which is fast). You should also compare `totalDocsExamined` and `totalKeysExamined` against `nReturned` — ideally they should be close to each other.

**Key Points:**
- `COLLSCAN`: Full collection scan — usually means a missing index.
- `IXSCAN`: Index scan — fast and targeted.
- `nReturned` vs `totalDocsExamined`: High examined / low returned means poor index selectivity.
- Look out for an in-memory `SORT` stage, which hits a 100MB memory limit if unindexed.

**Example:**
```js
db.orders.find({ userId: "u1" }).explain("executionStats");
// Check: winningPlan.stage -> "IXSCAN" (good) vs "COLLSCAN" (slow)
// Check: executionStats.totalDocsExamined vs executionStats.nReturned
```

**Hindi Summary:**
`explain("executionStats")` se hum dekh sakte hain ki query kaise chali — `COLLSCAN` matlab poora collection scan hua, aur `IXSCAN` matlab index use hua.
Hum `nReturned` aur `totalDocsExamined` compare karte hain; jitne kam extra docs scan honge, query utni fast hogi.
