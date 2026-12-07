# SQL2. What are SQL Joins (INNER, LEFT, RIGHT)?

**Interview Answer (Simple):**
SQL Joins let us combine rows from two or more tables using a matching column, usually an ID.
An `INNER JOIN` returns only the rows that have a match in both tables.
A `LEFT JOIN` returns all rows from the left table, plus matching rows from the right table (or `NULL` if there is no match).
A `RIGHT JOIN` does the opposite—it keeps all rows from the right table and matching rows from the left.

**Key Points:**
- `INNER JOIN`: Only matching records from both tables.
- `LEFT JOIN`: All records from the left table, matched or not (`NULL` for missing right values).
- `RIGHT JOIN`: All records from the right table, matched or not (`NULL` for missing left values).
- Joins avoid duplicating data by keeping related info in separate tables.

**Example:**
```sql
SELECT users.name, orders.total
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```

**Hindi Summary:**
SQL Join do tables ke data ko ek common column (jaise `user_id`) ke base par jodta hai.
`INNER JOIN` sirf dono tables ke matching rows dikhata hai.
`LEFT JOIN` left table ki saari rows rakhta hai aur `RIGHT JOIN` right table ki saari rows rakhta hai.
