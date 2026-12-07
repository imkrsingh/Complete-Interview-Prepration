# IQ5. Employee Manager Hierarchy Query (Self Join & Recursive CTE)

**Interview Answer (Simple):**
If I only need each employee's direct manager, I use a simple `LEFT JOIN` of the `employees` table to itself on `e.manager_id = m.id`. If I need the full management chain or org tree of unknown depth, I use a `WITH RECURSIVE` CTE. It starts from the top-level boss (`manager_id IS NULL`) and recursively joins down level by level.

**Key Points:**
- Self `LEFT JOIN` works for 1 level (employee + direct manager).
- `WITH RECURSIVE` handles unlimited hierarchy depth.
- Always have an anchor query (base case) and a `UNION ALL` recursive step.
- Track `level` or a path array to avoid infinite loops in bad data.

**Example:**
```sql
WITH RECURSIVE org_tree AS (
  SELECT id, name, manager_id, 1 AS level
  FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, e.manager_id, o.level + 1
  FROM employees e
  JOIN org_tree o ON e.manager_id = o.id
)
SELECT * FROM org_tree ORDER BY level, id;
```

**Hindi Summary:**
Sirf direct manager chahiye toh table ka self `LEFT JOIN` kaafi hai. Poora org tree ya multi-level hierarchy nikalne ke liye `WITH RECURSIVE` CTE use karte hain.
