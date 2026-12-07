# L5. What is Replication (Streaming vs Logical)

**Interview Answer (Simple):**
Replication copies data from a primary PostgreSQL server to one or more replica servers for high availability and read scaling. **Streaming Replication** copies the entire database cluster byte-for-byte using WAL records, so the replica is an exact read-only copy. **Logical Replication** uses a publish/subscribe model to replicate specific tables or rows, even across different PostgreSQL versions.

**Key Points:**
- **Streaming (Physical) Replication**: Replicates the whole instance, supports failover, and requires the same major PostgreSQL version.
- **Logical Replication**: Replicates selected tables (`CREATE PUBLICATION` / `CREATE SUBSCRIPTION`) and works across versions.
- Replication can be **Asynchronous** (faster, tiny lag risk) or **Synchronous** (zero data loss, slightly slower writes).
- Replicas are commonly used to offload heavy read/reporting queries from the primary.

**Example:**
```sql
-- On Primary: publish specific table changes
CREATE PUBLICATION my_pub FOR TABLE orders, users;

-- On Replica: subscribe to changes
CREATE SUBSCRIPTION my_sub
CONNECTION 'host=primary_ip dbname=app user=rep' PUBLICATION my_pub;
```

**Hindi Summary:**
`Streaming Replication` poore database cluster ki exact byte-by-byte copy banata hai WAL ke through — failover aur read replicas ke liye best hai.
`Logical Replication` publish/subscribe model se sirf selected tables copy karta hai aur alag PostgreSQL versions me bhi kaam karta hai.
Fast speed ke liye async aur zero data loss ke liye sync replication use karte hain.
