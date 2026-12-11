# J5. What are Generated Columns in PostgreSQL

**Interview Answer (Simple):**
A generated column is a column whose value is automatically computed from other columns in the same row, similar to a formula in Excel. Whenever you insert or update a row, PostgreSQL calculates and updates the generated column for you. Currently, PostgreSQL supports `STORED` generated columns, which save the computed result on disk so you can index and query it quickly.

**Key Points:**
- Defined with `GENERATED ALWAYS AS (expression) STORED`.
- Automatically stays in sync on every `INSERT` and `UPDATE` without needing a trigger.
- You cannot directly insert or update a generated column's value.
- Great for computed fields like `full_name`, `total_price`, or `tsvector` for full-text search, and can be indexed.

**Example:**
```sql
CREATE TABLE order_items (
    price NUMERIC,
    qty INT,
    total NUMERIC GENERATED ALWAYS AS (price * qty) STORED
);
INSERT INTO order_items (price, qty) VALUES (10.50, 3);
-- total is automatically 31.50
```

**Hindi Summary:**
Generated column ki value same row ke dusre columns se automatically calculate hoti hai, jaise Excel formula.
Jab bhi row insert ya update hoti hai, PostgreSQL iski value khud update kar deta hai.
`STORED` hone ki wajah se aap ispar index bhi laga sakte hain aur trigger likhne ki zaroorat nahi padti.
