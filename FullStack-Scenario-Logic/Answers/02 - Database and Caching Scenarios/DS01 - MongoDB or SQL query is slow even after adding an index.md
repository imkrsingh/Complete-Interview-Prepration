# DS01. MongoDB or SQL query is slow even after adding an index

**Interview Answer (Simple):**
First, I run `EXPLAIN` (or `.explain("executionStats")` in MongoDB) to see if the database is actually using the index or still doing a full table scan.
Often the index is ignored because of functions on the column, type mismatches, leading wildcards like `%abc`, or wrong column order in a compound index.
If the index is used and it is still slow, I check if the query is returning too many rows or fetching huge fields, and add pagination plus projection (`SELECT` only needed columns).
Finally, I check for lock contention, cold cache, or outdated table statistics (`ANALYZE`).

**Key Points:**
- Always verify with `EXPLAIN ANALYZE` or `explain("executionStats")` — never guess.
- Follow the ESR rule in compound indexes: Equality, Sort, Range.
- Avoid wrapping indexed columns in functions (e.g., `LOWER(email)`).
- Return only required fields and paginate with cursor/limit instead of huge offsets.

**Example:**
```sql
-- Slow: function on indexed column skips the index
SELECT * FROM users WHERE LOWER(email) = 'a@b.com';

-- Fast: store/query normalized email or use an expression index
SELECT id, name FROM users WHERE email = 'a@b.com';
```

**Hindi Summary:**
Index lagane ke baad bhi query slow hai toh sabse pehle `EXPLAIN` chalake dekho ki index use ho raha hai ya nahi.
Zyadatar compound index ka order galat hota hai, ya column pe function laga hota hai, ya bahut zyada rows fetch ho rahi hoti hain.
