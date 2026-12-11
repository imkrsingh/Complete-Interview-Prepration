# A6. What is a CTE (WITH clause) and why use it

**Interview Answer (Simple):**
A CTE, or Common Table Expression, is a temporary named result set defined using the `WITH` keyword at the start of a query. It only exists while that single query is running. We use CTEs to break complex queries into clean, readable steps instead of nesting multiple subqueries. You can also reference the same CTE multiple times in the main query.

**Key Points:**
- Defined with `WITH cte_name AS (...)` before `SELECT`, `INSERT`, `UPDATE`, or `DELETE`.
- Makes long SQL queries much easier to read, debug, and maintain.
- Scoped only to that single statement (unlike views or temp tables).
- Supports recursion via `WITH RECURSIVE` for tree or graph data.

**Example:**
```sql
WITH top_sales AS (
  SELECT user_id, SUM(amount) AS total
  FROM orders GROUP BY user_id
)
SELECT * FROM top_sales WHERE total > 1000;
```

**Hindi Summary:**
CTE (`WITH` clause) ek temporary named result hota hai jo sirf ek query ke dauran exist karta hai.
Iska main fayda yeh hai ki complex nested subqueries ko simple, readable steps mein tod sakte hain.
Code clean aur debug karna aasaan ho jaata hai, aur yeh view ya temp table ki tarah store nahi hota.
