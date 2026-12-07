# SR5. High Availability and Failover in PostgreSQL

**Interview Answer (Simple):**
High availability in PostgreSQL means keeping a standby replica in sync via WAL streaming replication so it can take over if the primary fails. In production, we use a cluster manager like Patroni (with etcd/Consul) to handle health checks, leader election, and automatic failover without split-brain. A load balancer or PgBouncer then routes app traffic to the current primary.

**Key Points:**
- Streaming replication ships WAL records continuously from primary to standby.
- Async replication is faster (low latency) but risks losing recent commits; Sync protects zero data loss.
- Tools like Patroni prevent split-brain using distributed consensus (`etcd`).
- Always pair HA with regular WAL archiving and tested point-in-time recovery (PITR).

**Example:**
```sql
-- Check if current node is primary (false) or standby replica (true)
SELECT pg_is_in_recovery() AS is_standby,
       pg_last_wal_receive_lsn() AS received_lsn,
       pg_last_wal_replay_lsn() AS replayed_lsn;
```

**Hindi Summary:**
High Availability ke liye WAL streaming replication ke saath standby server rakhte hain. Automatic failover aur split-brain se bachne ke liye production me Patroni jaise tools use kiye jaate hain.
