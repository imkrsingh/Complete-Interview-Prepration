# Q2. How does GROUP BY work

**Interview Answer (Simple):**
`GROUP BY` splits rows into groups that share the same value in one or more columns, so we can run aggregate functions on each group separately. For example, instead of getting the total sales for the whole company, `GROUP BY` lets us get total sales per department or per month. Any column in `SELECT` that is not inside an aggregate function must be listed in `GROUP BY`.

**Key Points:**
- **Grouping:** Combines rows with identical values in the specified column(s) into one summary row.
- **Per-Group Aggregates:** Functions like `COUNT`, `SUM`, and `AVG` run independently on each group.
- **SELECT Rule:** Every non-aggregated column in `SELECT` must appear in the `GROUP BY` clause.
- **Multiple Columns:** You can group by more than one column (e.g., `GROUP BY country, city`).

**Example:**
```sql
SELECT department, COUNT(*) AS emp_count, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC;
```

**Hindi Summary:**
`GROUP BY` ek jaisi values wali rows ka group banata hai taaki hum har group par alag se `COUNT`, `SUM`, ya `AVG` nikal sakein. Rule yeh hai ki `SELECT` mein jo bhi normal column ho (aggregate ke bina), woh `GROUP BY` mein hona zaroori hai.
