# P6. What are VACUUM, ANALYZE and Autovacuum in PostgreSQL

**Interview Answer (Simple):**
Because of MVCC, `UPDATE` and `DELETE` leave behind dead row versions in PostgreSQL. `VACUUM` cleans up those dead rows so their space can be reused, and updates the visibility map. `ANALYZE` collects statistics about table data so the query planner can pick fast plans. `Autovacuum` is a background process that runs both automatically so your database stays healthy.

**Key Points:**
- `VACUUM` marks dead tuple space as reusable (it does not shrink the file on disk; `VACUUM FULL` does, but locks the table).
- `VACUUM` also prevents transaction ID (XID) wraparound issues.
- `ANALYZE` updates row counts and value distributions in `pg_statistic`.
- Never disable `autovacuum` globally; tune it per heavy-write table if needed.

**Example:**
```sql
-- Manually clean dead tuples and update planner stats for a table:
VACUUM ANALYZE orders;

-- Check dead tuples and last autovacuum time:
SELECT relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables;
```

**Hindi Summary:**
MVCC ki wajah se `UPDATE` aur `DELETE` ke baad purani dead rows bach jaati hain, jinhe `VACUUM` saaf karta hai.
`ANALYZE` table ke statistics update karta hai taaki query planner sahi aur fast plan choose kare.
**Autovacuum** background mein yeh dono kaam apne aap karta rehta hai.
