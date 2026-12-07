# D4. Designing Audit Logs in PostgreSQL

**Interview Answer (Simple):**
Audit logs track who changed what data and when, which is essential for security and debugging. We create an append-only `audit_logs` table that stores the table name, record ID, action (`INSERT`, `UPDATE`, `DELETE`), actor ID, and `JSONB` columns for `old_data` and `new_data`. We can populate it from the application layer or automatically using PostgreSQL triggers.

**Key Points:**
- Store `old_data` and `new_data` as `JSONB` so one audit table works for any table.
- Keep `audit_logs` append-only (revoke `UPDATE` and `DELETE` on it).
- Index `(table_name, record_id)` and `created_at` for fast history lookups.
- Consider partitioning `audit_logs` by month if write volume is high.

**Example:**
```sql
CREATE TABLE audit_logs (
  id BIGSERIAL PRIMARY KEY,
  table_name TEXT NOT NULL,
  record_id TEXT NOT NULL,
  action TEXT NOT NULL,
  actor_id BIGINT,
  old_data JSONB,
  new_data JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Hindi Summary:**
Audit logs track karte hain ki kis user ne kab aur kya data change kiya. Iske liye ek append-only table banate hain jisme `old_data` aur `new_data` ko `JSONB` format mein save karte hain.
