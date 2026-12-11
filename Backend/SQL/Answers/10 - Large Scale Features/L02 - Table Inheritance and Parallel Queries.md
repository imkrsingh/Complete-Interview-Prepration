# L2. Table Inheritance and Parallel Queries

**Interview Answer (Simple):**
Table Inheritance lets a child table inherit all columns from a parent table using `INHERITS`, so querying the parent also returns child rows. While it was PostgreSQL's old way to do partitioning, declarative `PARTITION BY` is now strongly preferred. Parallel Queries allow PostgreSQL to use multiple CPU worker processes at the same time to scan, join, or aggregate large tables much faster.

**Key Points:**
- **Table Inheritance**: Child tables inherit columns, but primary keys, unique constraints, and foreign keys are not shared automatically.
- Use `ONLY parent_table` if you want to query just the parent without its child tables.
- **Parallel Queries**: Controlled by `max_parallel_workers_per_gather` (default 2) for big sequential/index scans, joins, and aggregates.
- Parallelism only kicks in when a query is large enough to outweigh worker startup overhead.

**Example:**
```sql
CREATE TABLE cities (name TEXT, pop INT);
CREATE TABLE capitals (state TEXT) INHERITS (cities);

-- Check if PostgreSQL uses parallel workers for a large scan
EXPLAIN SELECT COUNT(*) FROM large_orders;
```

**Hindi Summary:**
`Table Inheritance` me child table parent ke columns inherit karta hai, par ab partitioning ke liye iski jagah `PARTITION BY` use hota hai.
`Parallel Queries` me PostgreSQL ek badi query ko fast chalane ke liye multiple CPU workers ek saath use karta hai.
`EXPLAIN` me `Parallel Seq Scan` ya `Gather` dikhne ka matlab query parallel chal rahi hai.
