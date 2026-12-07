# AC05. What is Azure SQL Database vs Cosmos DB

**Interview Answer (Simple):**
**Azure SQL Database** is a fully managed relational database (SQL Server engine) with built-in backups, automated tuning, high availability, and **Read Scale-Out**—best for transactional systems needing strict ACID guarantees, joins, and schemas. **Azure Cosmos DB** is a globally distributed, multi-model **NoSQL** database offering single-digit millisecond reads/writes with **multi-region replication** and **5 tunable consistency levels**, plus a **MongoDB-compatible API** for MERN apps.

**Key Points:**
- **Azure SQL (PaaS):** Relational tables, ACID transactions, **DTU** or **vCore** pricing, serverless auto-pause option for dev/test; Azure also offers **Azure Database for PostgreSQL** (Flexible Server).
- **Cosmos DB (NoSQL):** Partition-key based horizontal scaling, **Request Units (RU/s)** billing, 99.999% multi-region SLA, supports NoSQL (Core) and MongoDB APIs.
- **Partition Key Rule:** Choosing a high-cardinality partition key (like `tenantId` or `userId`) is critical in Cosmos DB to avoid hot partitions.

**Example:**
```text
Orders, Billing, Strict Joins -> Azure SQL Database (or Azure PostgreSQL)
Global Catalog, IoT, Chat     -> Azure Cosmos DB (RU/s, Partition Key)
```

**Hindi Summary:**
Azure SQL managed relational DB hai (strict schema aur ACID joins ke liye). Cosmos DB globally distributed NoSQL DB hai jo millisecond latency aur multi-region writes deta hai (aur MongoDB API bhi support karta hai).
