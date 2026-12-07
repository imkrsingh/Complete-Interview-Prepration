# P7. How to optimize slow SQL queries

**Interview Answer (Simple):**
First, measure the query with `EXPLAIN (ANALYZE, BUFFERS)` to see where time is actually spent, such as a Sequential Scan on a large table. Next, add the right B-Tree, composite, or partial index for the `WHERE`, `JOIN`, and `ORDER BY` columns. Also avoid `SELECT *`, fix N+1 query loops in app code, and use keyset pagination instead of large `OFFSET`.

**Key Points:**
- Run `EXPLAIN (ANALYZE, BUFFERS)` and check `pg_stat_statements` to find the slowest queries.
- Add missing indexes, and avoid wrapping indexed columns in functions like `LOWER(col)` without an expression index.
- Replace `OFFSET 10000` with cursor/keyset pagination (`WHERE id > last_id LIMIT 20`).
- Fix N+1 queries by using a single `JOIN` or `WHERE id = ANY(...)` instead of querying inside a loop.

**Example:**
```sql
-- Slow: OFFSET scans and discards 50,000 rows
SELECT id, name FROM users ORDER BY id LIMIT 20 OFFSET 50000;

-- Fast: Keyset pagination jumps straight to id > 50000
SELECT id, name FROM users WHERE id > 50000 ORDER BY id LIMIT 20;
```

**Hindi Summary:**
Slow query fix karne ke liye sabse pehle `EXPLAIN ANALYZE` se bottleneck dekhein.
Sahi index lagayein, `SELECT *` aur function-wrapped `WHERE` conditions se bachein.
N+1 queries ko `JOIN` se replace karein aur bade `OFFSET` ki jagah keyset pagination use karein.
