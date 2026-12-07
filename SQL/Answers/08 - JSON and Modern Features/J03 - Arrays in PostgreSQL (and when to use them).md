# J3. Arrays in PostgreSQL (and when to use them)

**Interview Answer (Simple):**
PostgreSQL lets any column store an array of values, like `TEXT[]` or `INT[]`, right inside a single row. You can query arrays using `ANY`, `ALL`, or containment operators like `@>`, and even index them with a GIN index. Arrays are great for small, simple lists like tags or phone numbers where you don't need extra metadata per item. If items need their own attributes or foreign keys, a separate join table is better.

**Key Points:**
- Declare an array column by adding `[]` to any data type (e.g., `TEXT[]`).
- PostgreSQL arrays are 1-indexed (`tags[1]` is the first element).
- Use `= ANY(col)` or `@>` to filter rows containing specific elements, and GIN indexes to speed them up.
- Avoid arrays for large lists or when each item needs relationships or extra columns.

**Example:**
```sql
CREATE TABLE posts (id SERIAL, tags TEXT[]);
INSERT INTO posts (tags) VALUES (ARRAY['sql', 'postgres']);

SELECT * FROM posts WHERE 'sql' = ANY(tags);
SELECT * FROM posts WHERE tags @> ARRAY['postgres'];
```

**Hindi Summary:**
PostgreSQL me aap ek hi column me multiple values list ki tarah store kar sakte hain, jaise `TEXT[]`.
Chhoti lists jaise tags ya categories ke liye array best hai, aur ispar `GIN` index bhi lagta hai.
Agar har item ki extra details ya foreign key chahiye, to alag table banana better hota hai.
