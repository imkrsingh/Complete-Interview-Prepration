# Q3. Difference between WHERE and HAVING

**Interview Answer (Simple):**
Both `WHERE` and `HAVING` filter data, but they run at different stages of a query. `WHERE` filters individual rows before any grouping happens, so it cannot use aggregate functions like `SUM` or `COUNT`. `HAVING` filters groups after `GROUP BY` has run, which is why we use `HAVING` for conditions on aggregate values.

**Key Points:**
- **WHERE:** Filters raw rows before `GROUP BY`; works with `SELECT`, `UPDATE`, and `DELETE`.
- **HAVING:** Filters grouped rows after `GROUP BY`; only used with `SELECT` queries.
- **Aggregates:** You cannot put `COUNT(*)` or `SUM()` in `WHERE`, only in `HAVING`.
- **Best Practice:** Filter as much as possible with `WHERE` first to reduce the data before grouping.

**Example:**
```sql
SELECT department, COUNT(*) AS emp_count
FROM employees
WHERE is_active = TRUE
GROUP BY department
HAVING COUNT(*) > 5;
```

**Hindi Summary:**
`WHERE` grouping se pehle individual rows ko filter karta hai, isliye isme `COUNT` ya `SUM` use nahi kar sakte. `HAVING` `GROUP BY` ke baad groups ko filter karta hai, isliye aggregate conditions hamesha `HAVING` mein lagti hain.
