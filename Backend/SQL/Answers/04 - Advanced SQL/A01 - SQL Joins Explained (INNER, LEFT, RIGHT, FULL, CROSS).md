# A1. SQL Joins Explained (INNER, LEFT, RIGHT, FULL, CROSS)

**Interview Answer (Simple):**
Joins are used to combine rows from two or more tables based on a related column. `INNER JOIN` returns only the rows that match in both tables. `LEFT JOIN` returns all rows from the left table and matching rows from the right table, while `RIGHT JOIN` does the opposite. `FULL OUTER JOIN` keeps all rows from both tables with NULLs where there is no match, and `CROSS JOIN` pairs every row from the first table with every row from the second.

**Key Points:**
- `INNER JOIN`: Only matching rows from both tables.
- `LEFT JOIN` / `RIGHT JOIN`: All rows from one side, NULLs when no match on the other.
- `FULL OUTER JOIN`: All rows from both tables, matched where possible.
- `CROSS JOIN`: Cartesian product (rows in A × rows in B), no `ON` condition needed.

**Example:**
```sql
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d
  ON e.dept_id = d.id;
```

**Hindi Summary:**
Joins do ya zyada tables ke data ko ek common column ke basis par jodne ke liye use hote hain.
`INNER JOIN` sirf matching data deta hai, `LEFT`/`RIGHT` ek table ka poora data rakhte hain, aur `FULL` dono ka.
`CROSS JOIN` har row ko doosri table ki har row se pair kar deta hai.
