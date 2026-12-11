# SR3. Lock Monitoring and Troubleshooting Blocked Queries

**Interview Answer (Simple):**
When queries hang in production, I check `pg_stat_activity` together with `pg_blocking_pids(pid)` to immediately see which session is blocking others. Common culprits are long-running transactions holding row locks or `ALTER TABLE` waiting for an `ACCESS EXCLUSIVE` lock. Once identified, I inspect the blocker's query and either wait, `pg_cancel_backend`, or `pg_terminate_backend`.

**Key Points:**
- `pg_blocking_pids(pid)` is the quickest built-in way to find blocking sessions.
- `idle in transaction` sessions often hold locks silently and block migrations.
- Set `lock_timeout` before running DDL so migrations fail fast instead of queuing all traffic.
- Use `pg_cancel_backend(pid)` first (stops query), `pg_terminate_backend(pid)` as last resort.

**Example:**
```sql
SELECT pid, state, wait_event_type,
       pg_blocking_pids(pid) AS blocked_by,
       LEFT(query, 80) AS query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

**Hindi Summary:**
Blocked queries pakadne ke liye `pg_stat_activity` me `pg_blocking_pids(pid)` use karte hain. DDL chalane se pehle `lock_timeout` set karna chahiye taaki poori app traffic queue na ho.
