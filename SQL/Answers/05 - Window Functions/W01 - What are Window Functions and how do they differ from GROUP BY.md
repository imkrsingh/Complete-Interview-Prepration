# W1. What are Window Functions and how do they differ from GROUP BY

**Interview Answer (Simple):**
A window function performs a calculation across a set of rows related to the current row using the `OVER()` clause. Unlike `GROUP BY`, which collapses multiple rows into one summary row per group, a window function keeps all original rows intact. It simply adds the calculated value—like a rank, total, or average—to each row. This makes it easy to show both individual details and group totals in the same query.

**Key Points:**
- Uses `OVER (PARTITION BY ... ORDER BY ...)` to define the window of rows.
- `GROUP BY` reduces the number of rows; window functions preserve every row.
- `PARTITION BY` groups rows for calculation, similar to `GROUP BY` without collapsing.
- Window functions run after `WHERE`, `GROUP BY`, and `HAVING`, but before `ORDER BY`.

**Example:**
```sql
SELECT name, dept_id, salary,
  AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
FROM employees;
```

**Hindi Summary:**
Window function `OVER()` clause ke saath current row se jude rows par calculation karta hai.
`GROUP BY` saari rows ko collapse karke ek summary row banata hai, jabki window function har row ko waise hi rakhta hai aur bas ek naya column add kar deta hai.
Isse aap ek hi query mein individual row data aur group summary dono dekh sakte hain.
