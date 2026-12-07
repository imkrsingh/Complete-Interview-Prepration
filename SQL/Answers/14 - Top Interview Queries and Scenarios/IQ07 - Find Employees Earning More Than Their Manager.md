# IQ7. Find Employees Earning More Than Their Manager

**Interview Answer (Simple):**
This is a classic self-join question. I join the `employees` table to itself—aliasing one as `e` for employee and the other as `m` for manager—matching `e.manager_id = m.id`. Then I simply filter with `WHERE e.salary > m.salary`. Using an `INNER JOIN` automatically excludes top-level employees who have no manager.

**Key Points:**
- Self-join `employees e` with `employees m` on `e.manager_id = m.id`.
- `INNER JOIN` skips rows where `manager_id IS NULL`.
- Compare `e.salary > m.salary` in the `WHERE` clause.
- Index on `id` (primary key) and `manager_id` makes this join very fast.

**Example:**
```sql
SELECT e.name AS employee, e.salary AS emp_salary, m.name AS manager, m.salary AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

**Hindi Summary:**
Isme `employees` table ko khud se `JOIN` karte hain (`e.manager_id = m.id`), aur `WHERE e.salary > m.salary` laga kar un employees ko nikal lete hain jo manager se zyada kama rahe hain.
