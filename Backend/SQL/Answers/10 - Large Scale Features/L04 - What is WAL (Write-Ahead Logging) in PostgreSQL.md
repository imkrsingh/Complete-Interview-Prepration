# L4. What is WAL (Write-Ahead Logging) in PostgreSQL

**Interview Answer (Simple):**
WAL, or Write-Ahead Logging, is PostgreSQL's safety mechanism that guarantees data durability and crash recovery. Before any change is written to the actual table data files on disk, PostgreSQL first writes a record of that change to the sequential WAL log. If the server crashes, PostgreSQL replays the WAL on restart to recover committed data and keep the database consistent.

**Key Points:**
- Sequential WAL writes are much faster than random writes to table/index files during a transaction.
- Ensures **Atomicity** and **Durability** (the A and D in ACID).
- `CHECKPOINT` periodically flushes dirty data pages from memory to disk so crash recovery stays fast.
- WAL is also the foundation for **Streaming Replication** and **Point-in-Time Recovery (PITR)**.

**Example:**
```sql
-- View current WAL location (LSN) and check WAL settings
SELECT pg_current_wal_lsn();
SHOW wal_level; -- minimal, replica, or logical
```

**Hindi Summary:**
`WAL` (Write-Ahead Logging) ka matlab hai ki actual table files update karne se pehle har change ek log file me likha jata hai.
Agar server crash ho jaye, to restart par PostgreSQL WAL ko replay karke committed data wapas le aata hai.
WAL ki wajah se writes fast hoti hain aur replication aur Point-in-Time Recovery bhi possible hota hai.
