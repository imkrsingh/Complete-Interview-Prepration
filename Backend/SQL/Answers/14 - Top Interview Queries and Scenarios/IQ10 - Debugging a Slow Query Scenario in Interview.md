# IQ10. Debugging a Slow Query Scenario in Interview

**Interview Answer (Simple):**
When a query is slow, I first check `pg_stat_activity` to see if it's actually waiting on a lock rather than being slow itself. Next, I run `EXPLAIN (ANALYZE, BUFFERS)` to compare estimated vs actual rows and spot sequential scans or heavy sorts. From there, I usually fix missing indexes, rewrite non-sargable `WHERE` clauses, or run `ANALYZE` if table stats are stale.

**Key Points:**
- Step 1: Check `pg_stat_activity` for lock waits (`wait_event_type = 'Lock'`).
- Step 2: Run `EXPLAIN (ANALYZE, BUFFERS)` to find Seq Scans, spills to disk, or bad row estimates.
- Step 3: Check for functions on indexed columns (e.g., `LOWER(email)`), which block index use.
- Step 4: Add composite/partial indexes or run `VACUUM ANALYZE` to refresh stats.

**Example:**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders
WHERE user_id = 42 AND status = 'paid'
ORDER BY created_at DESC LIMIT 20;
-- Look for: Seq Scan vs Index Scan, actual vs estimated rows, Buffers: shared read
```

**Hindi Summary:**
Slow query debug karne ke liye pehle lock check karo, phir `EXPLAIN (ANALYZE, BUFFERS)` se Seq Scan ya galat row estimates pakdo. Uske baad sahi index lagao ya `VACUUM ANALYZE` chalao.
