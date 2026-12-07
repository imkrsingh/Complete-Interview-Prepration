# AC05. What is RDS (Multi-AZ vs Read Replicas) vs DynamoDB

**Interview Answer (Simple):**
**Amazon RDS** is a managed relational database (PostgreSQL, MySQL) where AWS handles backups, patching, and failover. Inside RDS, **Multi-AZ** creates a synchronous standby copy in another AZ purely for **high availability & automatic failover**, whereas **Read Replicas** use asynchronous replication to **scale read-heavy traffic** (analytics, feeds). **DynamoDB** is a fully managed serverless NoSQL key-value/document database designed for single-digit millisecond latency at massive scale.

**Key Points:**
- **RDS Multi-AZ:** High Availability (HA), synchronous replication, automatic DNS failover in ~60 seconds; you cannot read from the standby.
- **RDS Read Replicas:** Asynchronous, up to 15 replicas, reduces load on the primary DB for `SELECT` queries.
- **RDS Proxy:** Pools thousands of Lambda/Node.js connections so PostgreSQL doesn't run out of `max_connections`.
- **DynamoDB:** Serverless, auto-scales, single-digit ms latency, ideal for sessions, carts, and IoT; requires upfront access-pattern design.

**Example:**
```text
Write Queries -> RDS Primary (AZ-1a) ==[Sync]==> Standby (AZ-1b) [Failover]
                   │
                   └──[Async]──> Read Replica (Analytics / Read APIs)
```

**Hindi Summary:**
RDS managed SQL database hai: Multi-AZ failover/HA ke liye hota hai (standby par read nahi kar sakte), aur Read Replicas read traffic scale karne ke liye. DynamoDB serverless NoSQL hai jo massive scale par millisecond latency deta hai.
