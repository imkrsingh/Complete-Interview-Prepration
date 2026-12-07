# A7. What is a Recursive CTE (Hierarchy Queries)

**Interview Answer (Simple):**
A Recursive CTE is a CTE that calls itself repeatedly to process hierarchical or tree-structured data, like an org chart or category tree. It has two parts connected by `UNION ALL`: an anchor query that picks the starting rows, and a recursive query that joins back to the CTE to fetch the next level. PostgreSQL keeps running the recursive part until no new rows are returned.

**Key Points:**
- Written using `WITH RECURSIVE cte_name AS (...)`.
- Anchor member: Base query that runs once to get the root rows.
- Recursive member: References `cte_name` to fetch child/parent rows step by step.
- Always include a stop condition or depth limit to avoid infinite loops.

**Example:**
```sql
WITH RECURSIVE org AS (
  SELECT id, name, manager_id FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, e.manager_id
  FROM employees e JOIN org o ON e.manager_id = o.id
)
SELECT * FROM org;
```

**Hindi Summary:**
Recursive CTE ek aisi CTE hoti hai jo khud ko baar-baar call karti hai, jaise manager-employee hierarchy ya folder tree nikalne ke liye.
Ismein do parts hote hain: ek anchor query (starting point) aur ek recursive query jo agle level ka data laati hai.
Yeh tab tak chalti hai jab tak naye rows milna band na ho jayein.
