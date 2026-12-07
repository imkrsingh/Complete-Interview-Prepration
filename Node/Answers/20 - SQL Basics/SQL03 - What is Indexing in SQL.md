# SQL3. What is Indexing in SQL?

**Interview Answer (Simple):**
An index in SQL is like the index page at the back of a book—it helps the database find rows without reading the whole table.
Without an index, SQL has to scan every single row one by one, which gets slow on large tables.
With an index on a column like `email`, lookups become much faster.
The trade-off is that indexes take extra disk space and slightly slow down `INSERT`, `UPDATE`, and `DELETE` operations.

**Key Points:**
- Speeds up `SELECT` queries, `WHERE` filters, `JOIN`, and `ORDER BY`.
- Primary keys and unique constraints automatically get indexes.
- Uses extra storage and adds overhead on write operations because the index must be updated too.
- Only index columns that are frequently searched or joined.

**Example:**
```sql
CREATE INDEX idx_users_email ON users(email);

-- Now this lookup is much faster
SELECT id, name FROM users WHERE email = 'asha@example.com';
```

**Hindi Summary:**
SQL index bilkul book ke index jaisa hota hai jo database ko bina poori table padhe data dhundhne mein madad karta hai.
Isse `SELECT` queries bahut fast ho jaati hain, par writes (`INSERT`/`UPDATE`) thode slow aur storage thoda zyada lagta hai.
Isliye sirf unhi columns par index lagana chahiye jin par baar-baar search hota hai.
