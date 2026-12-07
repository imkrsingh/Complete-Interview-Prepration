# P2. Composite, Partial and Expression Indexes in PostgreSQL

**Interview Answer (Simple):**
A composite index covers multiple columns together and follows the leftmost-prefix rule, meaning column order matters. A partial index only indexes rows matching a `WHERE` condition, making it much smaller and faster. An expression index stores the result of a function or expression, like `LOWER(email)`, so queries using that exact expression can use the index.

**Key Points:**
- **Composite:** `(user_id, created_at)` helps queries filtering by `user_id` alone or both, not `created_at` alone.
- **Partial:** Ideal when you mostly query active or non-deleted rows (`WHERE deleted_at IS NULL`).
- **Expression:** Needed when `WHERE` transforms a column, e.g., `LOWER(email)` or `DATE(created_at)`.
- Smaller indexes fit better in RAM and cost less to maintain on writes.

**Example:**
```sql
-- Composite index
CREATE INDEX idx_orders_user_date ON orders (user_id, created_at DESC);
-- Partial index (only active users)
CREATE INDEX idx_active_users ON users (email) WHERE is_active = true;
-- Expression index (case-insensitive email)
CREATE INDEX idx_lower_email ON users (LOWER(email));
```

**Hindi Summary:**
**Composite index** ek se zyada columns par banta hai aur usme column order bahut zaroori hota hai.
**Partial index** sirf `WHERE` condition wali rows ko index karta hai, jisse index chhota aur fast rehta hai.
**Expression index** tab kaam aata hai jab query mein `LOWER(email)` jaise functions use ho rahe hon.
