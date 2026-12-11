# IQ1. Find Second Highest Salary (and Nth Highest)

**Interview Answer (Simple):**
To find the second highest salary, I usually use `DENSE_RANK()` in a CTE or subquery. `DENSE_RANK()` handles ties properly so two people with the top salary don't break the result. For a quick answer on just the second highest, `MAX(salary)` where salary is less than the overall `MAX(salary)` also works cleanly. Wrapping it in `SELECT` or `COALESCE` returns `NULL` if no second salary exists.

**Key Points:**
- `DENSE_RANK()` avoids skipping ranks when there are duplicate salaries.
- `LIMIT 1 OFFSET N-1` with `DISTINCT` works, but `DENSE_RANK()` is safer and scales to Nth.
- Use `MAX()` with a subquery when you only need the 2nd highest.
- Always handle the empty or single-row table case (returning `NULL`).

**Example:**
```sql
WITH ranked AS (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
  FROM employees
)
SELECT MAX(salary) AS nth_highest_salary
FROM ranked
WHERE rnk = 2; -- Change 2 to N for Nth highest
```

**Hindi Summary:**
Second ya Nth highest salary nikalne ke liye `DENSE_RANK()` best hai kyunki yeh duplicate salaries par rank skip nahi karta. Sirf 2nd highest ke liye `WHERE salary < (SELECT MAX(salary))` bhi simple aur fast hai.
