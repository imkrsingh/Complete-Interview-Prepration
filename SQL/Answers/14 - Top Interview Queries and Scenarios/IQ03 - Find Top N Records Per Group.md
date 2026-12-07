# IQ3. Find Top N Records Per Group

**Interview Answer (Simple):**
To get the top N records per group, like top 3 salaries per department, I use a window function inside a CTE. I partition by the group column, order by the metric descending, and filter where the rank is `<= N`. I choose `ROW_NUMBER()` for strictly N rows, or `DENSE_RANK()` if ties should be included.

**Key Points:**
- `PARTITION BY` resets the ranking for each group.
- `ROW_NUMBER()` gives exact N rows; `DENSE_RANK()` keeps ties.
- Filter the rank in an outer query or CTE (window functions cannot go in `WHERE`).
- An index on `(group_col, sort_col DESC)` helps performance.

**Example:**
```sql
WITH ranked_emp AS (
  SELECT name, department_id, salary,
         DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
  FROM employees
)
SELECT name, department_id, salary
FROM ranked_emp
WHERE rnk <= 3;
```

**Hindi Summary:**
Har group ke top N records nikalne ke liye `PARTITION BY` ke saath `ROW_NUMBER()` ya `DENSE_RANK()` use karte hain. Phir outer query me `WHERE rnk <= N` laga kar filter kar lete hain.
