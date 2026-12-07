# J2. How to query and index JSONB data

**Interview Answer (Simple):**
You can query `JSONB` columns using special operators like `->`, `->>`, and `@>`. The `->` operator returns a JSON object, while `->>` returns the value as plain text, and `@>` checks if one JSON contains another. To make `JSONB` queries fast, you create a GIN index on the column, which speeds up containment and key-existence checks.

**Key Points:**
- `->` extracts a JSON field as JSON; `->>` extracts it as text.
- `@>` checks if the left JSONB contains the right JSONB (great with GIN indexes).
- `?` checks if a specific top-level key exists in the JSONB document.
- Use `CREATE INDEX ... USING GIN (col)` for general JSONB queries, or a B-tree expression index for a single frequent key.

**Example:**
```sql
CREATE INDEX idx_users_prefs ON users USING GIN (prefs);

SELECT name, prefs->>'theme' AS theme
FROM users
WHERE prefs @> '{"notifications": true}'
  AND prefs ? 'theme';
```

**Hindi Summary:**
`JSONB` query karne ke liye `->` (JSON output), `->>` (text output), aur `@>` (contains check) use karte hain.
Fast search ke liye `JSONB` column par `GIN` index banaya jata hai.
Agar sirf ek fixed key par filter karna ho, to us expression par B-tree index bhi bana sakte hain.
