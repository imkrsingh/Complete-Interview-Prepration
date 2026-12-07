# SR1. How the PostgreSQL Query Planner and Cost Estimation Work

**Interview Answer (Simple):**
PostgreSQL uses a cost-based optimizer to pick the fastest execution plan for a query. It estimates how many rows each step will return using table statistics from `pg_statistic` and calculates a cost in arbitrary units based on disk I/O and CPU work. Then it compares plans—like Seq Scan vs Index Scan, or Nested Loop vs Hash Join—and picks the lowest-cost plan.

**Key Points:**
- Cost = I/O cost (`seq_page_cost`, `random_page_cost`) + CPU cost (`cpu_tuple_cost`).
- Row estimates rely on `ANALYZE` stats (most common values, histograms, distinct counts).
- On SSDs, lowering `random_page_cost` (e.g., from `4.0` to `1.1`) encourages index scans.
- Join strategies chosen by cost: Nested Loop (small), Hash Join (medium/large), Merge Join (sorted).

**Example:**
```sql
EXPLAIN (COSTS, ANALYZE)
SELECT u.name, COUNT(o.id)
FROM users u
JOIN orders o ON o.user_id = u.id
GROUP BY u.name;
-- Output shows startup_cost..total_cost and estimated rows vs actual rows
```

**Hindi Summary:**
PostgreSQL ka planner cost-based hota hai—yeh I/O aur CPU cost calculate karke sabse sasta plan chunta hai. Sahi row estimation ke liye `ANALYZE` se updated table statistics hona bahut zaroori hai.
