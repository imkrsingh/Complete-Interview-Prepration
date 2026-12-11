# L1. What is Table Partitioning in PostgreSQL

**Interview Answer (Simple):**
Table Partitioning splits one huge logical table into smaller physical child tables—called partitions—based on a column like date or region. You still query the parent table normally, and PostgreSQL automatically skips partitions that don't match your `WHERE` clause (partition pruning). This keeps indexes smaller, queries faster, and makes deleting old data instant with `DROP TABLE` instead of slow `DELETE`.

**Key Points:**
- Three built-in types: **Range** (dates/numbers), **List** (regions/statuses), and **Hash** (even distribution by ID).
- **Partition pruning** lets PostgreSQL scan only the relevant partitions instead of the whole dataset.
- Dropping an old partition (`DROP TABLE logs_2023`) avoids vacuum bloat and table locks.
- Usually worth considering when a single table grows into tens or hundreds of millions of rows.

**Example:**
```sql
CREATE TABLE logs (
    id BIGINT, created_at DATE NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE logs_2025_01 PARTITION OF logs
FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

**Hindi Summary:**
Table Partitioning ek bade table ko chhote-chhote physical tables me tod deta hai, jaise month-wise ya region-wise.
Query karte waqt PostgreSQL sirf kaam ke partitions scan karta hai (partition pruning), jisse speed badhti hai.
Purana data delete karne ke liye `DELETE` ki jagah seedha purana partition `DROP` kar sakte hain.
