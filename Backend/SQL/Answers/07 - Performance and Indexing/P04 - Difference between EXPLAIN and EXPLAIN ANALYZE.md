# P4. Difference between EXPLAIN and EXPLAIN ANALYZE

**Interview Answer (Simple):**
`EXPLAIN` shows the query execution plan that PostgreSQL's planner *estimates* it will use, without actually running the query. `EXPLAIN ANALYZE` actually *runs* the query and shows both the estimated plan and the real execution times and row counts. Because `EXPLAIN ANALYZE` executes the query, you should wrap `INSERT`, `UPDATE`, or `DELETE` in a `BEGIN ... ROLLBACK` block when testing.

**Key Points:**
- `EXPLAIN` is instant and safe because it never executes the query.
- `EXPLAIN ANALYZE` reveals real timing (`actual time`), actual rows returned, and planner misestimates.
- Adding `BUFFERS` (`EXPLAIN (ANALYZE, BUFFERS)`) shows how many disk/memory pages were read.
- Look for big gaps between `estimated rows` and `actual rows` — that often means stale stats.

**Example:**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE customer_id = 42 AND status = 'paid';

-- Safe way to test an UPDATE:
BEGIN;
EXPLAIN ANALYZE UPDATE orders SET status = 'shipped' WHERE id = 10;
ROLLBACK;
```

**Hindi Summary:**
`EXPLAIN` query ko bina chalaye sirf uska estimated execution plan dikhata hai.
`EXPLAIN ANALYZE` query ko sach mein run karta hai aur real time aur actual row count batata hai.
Agar `UPDATE` ya `DELETE` par `EXPLAIN ANALYZE` chalana ho toh `BEGIN` aur `ROLLBACK` ke andar chalayein.
