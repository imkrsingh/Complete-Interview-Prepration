# SR2. Statistics and pg_stat_statements for Slow Query Tuning

**Interview Answer (Simple):**
To tune a database proactively, I enable `pg_stat_statements`, which tracks every normalized query's execution count, total time, and mean time. I sort by `total_exec_time` to find queries consuming the most overall database time, not just single slow runs. I also check `pg_stat_user_tables` and run `ANALYZE` when autovacuum stats fall behind.

**Key Points:**
- `pg_stat_statements` groups identical queries with different parameters into one row.
- Focus on high `total_exec_time` (frequent + moderately slow) and high `mean_exec_time`.
- Check `shared_blks_read` vs `shared_blks_hit` to spot poor cache hit ratios.
- Use `CREATE STATISTICS` for correlated columns (e.g., `city` and `zip_code`).

**Example:**
```sql
SELECT query, calls,
       ROUND(total_exec_time::numeric, 2) AS total_ms,
       ROUND(mean_exec_time::numeric, 2) AS avg_ms
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

**Hindi Summary:**
Production me top slow queries pakadne ke liye `pg_stat_statements` best tool hai. `total_exec_time` aur `mean_exec_time` dekh kar hum sabse zyada load dalne wali queries ko optimize karte hain.
