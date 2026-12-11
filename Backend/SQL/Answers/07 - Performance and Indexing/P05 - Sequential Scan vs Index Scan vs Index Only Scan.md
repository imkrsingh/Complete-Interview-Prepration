# P5. Sequential Scan vs Index Scan vs Index Only Scan

**Interview Answer (Simple):**
A Sequential Scan reads every page of the table from start to finish, which is fast for small tables or when fetching most of the rows. An Index Scan uses the index to find matching row locations and then fetches the full rows from the table heap. An Index Only Scan reads everything it needs directly from the index without touching the table heap at all, making it the fastest.

**Key Points:**
- **Seq Scan:** Best when table is tiny or query returns a large percentage of rows (e.g., > 15–20%).
- **Index Scan:** Reads index + jumps to table heap to check visibility and fetch other columns.
- **Index Only Scan:** Needs all `SELECT` and `WHERE` columns in the index (use `INCLUDE`) and an up-to-date visibility map (`VACUUM`).
- **Bitmap Index Scan:** Collects matching row pointers first, then reads table pages in order for medium-sized results.

**Example:**
```sql
-- Covering index enables Index Only Scan for this query:
CREATE INDEX idx_users_email_name ON users (email) INCLUDE (name);

EXPLAIN ANALYZE
SELECT name FROM users WHERE email = 'sam@example.com';
```

**Hindi Summary:**
**Sequential Scan** poori table ko shuru se end tak padhta hai, jo chhoti tables ke liye theek hai.
**Index Scan** index se row ka address nikal kar table se baaki data lata hai.
**Index Only Scan** sabse fast hai kyunki saara data seedha index se hi mil jaata hai, table kholni nahi padti.
