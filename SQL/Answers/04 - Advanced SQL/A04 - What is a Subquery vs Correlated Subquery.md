# A4. What is a Subquery vs Correlated Subquery

**Interview Answer (Simple):**
A regular subquery is a query nested inside another query that runs once, and its result is passed to the outer query. A correlated subquery depends on a column from the outer query, so it runs once for every row processed by the outer query. Because of that row-by-row execution, correlated subqueries can be slower on large tables. Often, you can rewrite them using `JOIN` or a CTE for better performance.

**Key Points:**
- Regular subquery: Independent of the outer query; executes once.
- Correlated subquery: References outer query columns; executes per outer row.
- Can be used in `SELECT`, `FROM`, or `WHERE` clauses.
- Joins or window functions are often faster alternatives to correlated subqueries.

**Example:**
```sql
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (
  SELECT AVG(salary) FROM employees
  WHERE dept_id = e.dept_id
);
```

**Hindi Summary:**
Normal subquery outer query se independent hoti hai aur sirf ek baar chalti hai.
Correlated subquery outer query ke column par depend karti hai aur har row ke liye baar-baar run hoti hai.
Bade data par correlated subquery slow ho sakti hai, isliye aksar `JOIN` ya CTE better option hota hai.
