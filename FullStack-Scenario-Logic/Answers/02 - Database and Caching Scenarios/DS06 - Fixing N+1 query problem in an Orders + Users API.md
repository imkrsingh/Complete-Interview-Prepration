# DS06. Fixing N+1 query problem in an Orders + Users API

**Interview Answer (Simple):**
An N+1 problem happens when I run 1 query to fetch N orders, and then loop over them to run N separate queries to fetch each order's user.
To fix it in SQL, I use a `JOIN` to get orders and users in a single query, or use `WHERE id IN (...)` to batch-fetch all users in 1 extra query.
In ORMs like Prisma, Sequelize, or Mongoose, I use eager loading (`include`, `populate`) or `DataLoader` for GraphQL.
I catch N+1 issues early by enabling query logging in development and checking query counts per request.

**Key Points:**
- 1 query for 100 orders + 100 queries for users = 101 round-trips (very slow).
- Fix with SQL `JOIN`, `WHERE user_id IN (...)`, or ORM `include` / `populate`.
- Batching (`IN` clause) is often cleaner than huge joins for 1-to-many relations.
- In GraphQL APIs, use `DataLoader` to automatically batch and deduplicate per request.

**Example:**
```sql
-- Bad: 1 query for orders + N queries inside a loop
-- Good: 1 query using JOIN (or 2 queries using WHERE id IN (...))
SELECT o.id, o.total, u.name, u.email
FROM orders o
JOIN users u ON o.user_id = u.id
LIMIT 20;
```

**Hindi Summary:**
N+1 problem matlab pehle 100 orders ke liye 1 query, phir loop mein har order ke user ke liye 100 alag queries chalana.
Isko fix karne ke liye SQL `JOIN`, `WHERE id IN (...)` batching, ya ORM ka `include`/`populate` use karo.
