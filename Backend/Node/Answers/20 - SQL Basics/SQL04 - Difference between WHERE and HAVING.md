# SQL4. Difference between WHERE and HAVING?

**Interview Answer (Simple):**
Both `WHERE` and `HAVING` filter data, but they run at different stages of a query.
`WHERE` filters individual rows *before* any grouping happens.
`HAVING` filters grouped results *after* `GROUP BY` and aggregate functions like `COUNT()` or `SUM()` run.
So you use `WHERE` for normal column conditions, and `HAVING` for conditions on aggregated totals.

**Key Points:**
- `WHERE` runs before `GROUP BY` and cannot use aggregate functions like `COUNT()` or `SUM()`.
- `HAVING` runs after `GROUP BY` and is meant for aggregate conditions.
- `WHERE` works with `SELECT`, `UPDATE`, and `DELETE`; `HAVING` is used with `SELECT` and `GROUP BY`.
- Filtering early with `WHERE` makes queries faster because fewer rows get grouped.

**Example:**
```sql
SELECT department, COUNT(*) AS emp_count
FROM employees
WHERE active = true
GROUP BY department
HAVING COUNT(*) > 5;
```

**Hindi Summary:**
`WHERE` aur `HAVING` dono data filter karte hain, par alag stage par kaam karte hain.
`WHERE` grouping se pehle individual rows ko filter karta hai, jabki `HAVING` `GROUP BY` ke baad aggregate values (`COUNT`, `SUM`) par lagta hai.
Pehle `WHERE` se rows kam karna query ko fast banata hai.
