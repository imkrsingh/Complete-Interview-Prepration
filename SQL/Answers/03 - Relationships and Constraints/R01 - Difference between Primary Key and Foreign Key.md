# R1. Difference between Primary Key and Foreign Key

**Interview Answer (Simple):**
A Primary Key uniquely identifies each row in its own table—it must be unique and cannot be `NULL`. A Foreign Key is a column in one table that points to the Primary Key of another table to create a link between them. While a table can have only one Primary Key, it can have multiple Foreign Keys referencing different tables.

**Key Points:**
- **Primary Key:** Uniquely identifies every row, cannot be `NULL`, only one per table.
- **Foreign Key:** Links two tables together and enforces referential integrity (no orphan invalid IDs).
- **Duplicates & NULLs:** Primary Keys never allow duplicates or `NULL`s; Foreign Keys can have duplicates and `NULL`s (unless restricted).
- **Auto Index:** PostgreSQL automatically creates an index on a Primary Key, but not on a Foreign Key.

**Example:**
```sql
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR(100)
);
CREATE TABLE orders (
  id INT PRIMARY KEY,
  user_id INT REFERENCES users(id)
);
```

**Hindi Summary:**
Primary Key kisi table ki har row ko uniquely identify karti hai—yeh duplicate ya `NULL` nahi ho sakti. Foreign Key ek table ko doosri table ki Primary Key se jodti hai taaki dono tables ke beech valid relationship bana rahe.
