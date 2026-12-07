# D5. Implementing Soft Delete in PostgreSQL

**Interview Answer (Simple):**
Soft delete means marking a record as deleted instead of permanently removing it with `DELETE`. We add a nullable `deleted_at TIMESTAMPTZ` column (or `is_deleted` boolean), and update it to `NOW()` when a user deletes the row. Every normal read query filters `WHERE deleted_at IS NULL`, and we can use partial indexes so unique constraints still work for active records.

**Key Points:**
- `deleted_at TIMESTAMPTZ NULL` is better than a boolean because it records when it was deleted.
- Use a partial unique index (`WHERE deleted_at IS NULL`) so a deleted user's email can be re-registered.
- Use partial indexes on active rows to keep queries fast as deleted rows grow.
- Be careful with foreign keys and `ON DELETE CASCADE`, which only triggers on hard deletes.

**Example:**
```sql
ALTER TABLE users ADD COLUMN deleted_at TIMESTAMPTZ;

CREATE UNIQUE INDEX idx_users_active_email
ON users (email) WHERE deleted_at IS NULL;

-- Soft delete a user
UPDATE users SET deleted_at = NOW() WHERE id = 10;
```

**Hindi Summary:**
Soft delete mein row ko permanently delete karne ki jagah `deleted_at` column mein timestamp set kar dete hain. Active records ke liye `WHERE deleted_at IS NULL` lagate hain aur partial unique index use karte hain.
