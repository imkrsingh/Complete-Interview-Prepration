# IQ9. Common PostgreSQL Commands Cheat Sheet

**Interview Answer (Simple):**
In day-to-day PostgreSQL work, I use `psql` meta-commands like `\dt` to list tables, `\d table_name` to inspect columns and indexes, and `\l` to list databases. For performance and debugging, I rely on `EXPLAIN ANALYZE` and `pg_stat_activity`. For backups and restores, I use `pg_dump` and `pg_restore`.

**Key Points:**
- `\l`, `\c db`, `\dt`, `\d+ table` help navigate databases and schemas quickly.
- `EXPLAIN (ANALYZE, BUFFERS)` shows actual execution plan and disk/cache hits.
- `SELECT * FROM pg_stat_activity` shows currently running queries and locks.
- `pg_dump -Fc` creates a compressed custom backup for `pg_restore`.

**Example:**
```sql
\c mydb                  -- Switch database
\dt                      -- List tables
\d+ orders               -- Describe table + indexes + size
\x auto                  -- Toggle expanded output nicely
SELECT pid, state, query FROM pg_stat_activity WHERE state <> 'idle';
```

**Hindi Summary:**
PostgreSQL me `\l`, `\c`, `\dt`, aur `\d+` daily navigation ke liye best hain. Query debug karne ke liye `EXPLAIN ANALYZE` aur `pg_stat_activity`, aur backup ke liye `pg_dump` use karte hain.
