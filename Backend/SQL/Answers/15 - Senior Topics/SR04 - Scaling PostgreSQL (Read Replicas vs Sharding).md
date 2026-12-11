# SR4. Scaling PostgreSQL (Read Replicas vs Sharding)

**Interview Answer (Simple):**
Before sharding, I always scale vertically, optimize queries, and add connection pooling like PgBouncer. For read-heavy workloads, I add Read Replicas using streaming replication so `SELECT` queries spread across multiple nodes. Sharding—splitting data across independent servers by a shard key—is only needed when write volume or data size exceeds what a single primary can handle.

**Key Points:**
- Read Replicas scale reads easily, but all writes still go to one primary.
- Watch out for replication lag on replicas right after a user writes data.
- Sharding (e.g., Citus or app-level) scales writes and storage, but makes cross-shard joins hard.
- Use PgBouncer and table partitioning before jumping to full sharding.

**Example:**
```sql
-- Check replication lag on a PostgreSQL primary
SELECT client_addr, state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;
```

**Hindi Summary:**
Reads scale karne ke liye Read Replicas best aur simple hain, par writes ek hi primary par jaate hain. Jab writes ya data size ek server se bada ho jaye, tabhi Sharding ki taraf jaate hain.
