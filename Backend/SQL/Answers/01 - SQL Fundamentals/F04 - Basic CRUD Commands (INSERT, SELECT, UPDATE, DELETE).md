# F4. Basic CRUD Commands (INSERT, SELECT, UPDATE, DELETE)

**Interview Answer (Simple):**
CRUD stands for Create, Read, Update, and Delete, which are the four basic operations in any database. In SQL, we use `INSERT` to add new rows, `SELECT` to read data, `UPDATE` to modify existing rows, and `DELETE` to remove rows. Always remember to use a `WHERE` clause with `UPDATE` and `DELETE` so you do not accidentally change every row in the table.

**Key Points:**
- **Create (`INSERT INTO`):** Adds one or more new records into a table.
- **Read (`SELECT`):** Fetches specific columns or all columns (`*`) from a table.
- **Update (`UPDATE ... SET`):** Changes values in existing rows matching a `WHERE` condition.
- **Delete (`DELETE FROM`):** Removes rows matching a `WHERE` condition.

**Example:**
```sql
INSERT INTO users (name, age) VALUES ('Asha', 25);
SELECT name, age FROM users WHERE age > 20;
UPDATE users SET age = 26 WHERE name = 'Asha';
DELETE FROM users WHERE name = 'Asha';
```

**Hindi Summary:**
CRUD ka matlab hai Create, Read, Update aur Delete. SQL mein naya data daalne ke liye `INSERT`, dekhne ke liye `SELECT`, badalne ke liye `UPDATE`, aur hatane ke liye `DELETE` use hota hai—aur `UPDATE`/`DELETE` mein `WHERE` lagana bahut zaroori hai.
