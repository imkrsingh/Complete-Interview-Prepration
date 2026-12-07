# R4. What is ON DELETE CASCADE vs SET NULL vs RESTRICT

**Interview Answer (Simple):**
These options tell PostgreSQL what to do with child rows when a referenced parent row is deleted. `ON DELETE CASCADE` automatically deletes all matching child rows too. `ON DELETE SET NULL` keeps the child rows but sets their Foreign Key column to `NULL`, while `ON DELETE RESTRICT` blocks the parent deletion completely if any child rows still exist.

**Key Points:**
- **CASCADE:** Deletes parent and all dependent child rows automatically (good for order items when an order is deleted).
- **SET NULL:** Keeps child records for history/auditing and clears the Foreign Key reference.
- **RESTRICT / NO ACTION:** Prevents deleting the parent if child rows exist (`NO ACTION` is the default in PostgreSQL).

**Example:**
```sql
CREATE TABLE comments (
  id SERIAL PRIMARY KEY,
  post_id INT REFERENCES posts(id) ON DELETE CASCADE,
  author_id INT REFERENCES users(id) ON DELETE SET NULL
);
```

**Hindi Summary:**
Jab parent row delete hoti hai toh child rows ka kya hoga, yeh rules woh decide karte hain. `CASCADE` child rows ko bhi delete kar deta hai, `SET NULL` child rows ki Foreign Key ko `NULL` kar deta hai, aur `RESTRICT` parent ko delete hone hi nahi deta jab tak child rows maujood hain.
