# MI5. Covered Queries in MongoDB

**Interview Answer (Simple):**
A covered query is a query that MongoDB can answer completely from the index itself, without ever reading the actual document from disk. For a query to be covered, every field in the filter AND every field in the projection must be part of the index, and you must explicitly exclude `_id` (unless `_id` is in the index). In `explain()`, you will see `totalDocsExamined: 0`, which makes it the fastest possible query type.

**Key Points:**
- Filter fields + projected fields must all be inside the same index.
- Explicitly set `_id: 0` in projection if `_id` is not in the index.
- `totalDocsExamined: 0` in `explain("executionStats")` confirms a covered query.
- Does not work if any indexed field is an array or embedded subdocument in certain cases.

**Example:**
```js
db.users.createIndex({ email: 1, name: 1 });

// Covered query: only reads from index, 0 docs examined
db.users.find({ email: "a@test.com" }, { _id: 0, name: 1 });
```

**Hindi Summary:**
Covered query woh hoti hai jiska poora jawab MongoDB sirf index se hi de deta hai, disk se actual document padhne ki zaroorat hi nahi padti.
Iske liye filter aur projection ke saare fields index mein hone chahiye aur `_id: 0` rakhna padta hai (`totalDocsExamined: 0`).
