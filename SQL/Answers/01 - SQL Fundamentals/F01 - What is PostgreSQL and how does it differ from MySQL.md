# F1. What is PostgreSQL and how does it differ from MySQL

**Interview Answer (Simple):**
PostgreSQL is a powerful, open-source relational database that strictly follows SQL standards. While both PostgreSQL and MySQL store data in tables, PostgreSQL is known for handling complex queries, custom data types, and JSON very well. MySQL is often chosen for simpler, read-heavy web apps because it is easy to set up and fast for basic reads.

**Key Points:**
- **SQL Compliance:** PostgreSQL is strictly SQL-compliant; MySQL can be more lenient by default.
- **Data Types:** PostgreSQL supports advanced types like `JSONB`, arrays, `UUID`, and custom types natively.
- **Concurrency:** PostgreSQL uses MVCC cleanly so readers never block writers and writers never block readers.
- **Extensibility:** You can add custom functions, operators, and extensions (like PostGIS) in PostgreSQL.

**Example:**
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  profile JSONB
);
```

**Hindi Summary:**
PostgreSQL ek advanced open-source database hai jo complex queries aur JSONB jaise data types ko bahut achhe se handle karta hai. MySQL simple aur read-heavy websites ke liye fast aur easy hai, jabki PostgreSQL data integrity aur complex backend systems ke liye best maana jaata hai.
