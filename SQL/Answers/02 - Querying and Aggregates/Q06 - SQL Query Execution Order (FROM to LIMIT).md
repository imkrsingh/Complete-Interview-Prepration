# Q6. SQL Query Execution Order (FROM to LIMIT)

**Interview Answer (Simple):**
Even though we write `SELECT` first, SQL does not actually run `SELECT` first. The database starts with `FROM` and `JOIN` to gather the tables, then filters rows with `WHERE`, groups them with `GROUP BY`, and filters groups with `HAVING`. Only after that does it evaluate `SELECT`, sort with `ORDER BY`, and finally slice the result with `LIMIT` and `OFFSET`.

**Key Points:**
- **Execution Order:** `FROM / JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT / OFFSET`.
- **Why Aliases Fail in WHERE:** Because `WHERE` runs before `SELECT`, you cannot use a `SELECT` column alias inside `WHERE`.
- **Why Aliases Work in ORDER BY:** `ORDER BY` runs after `SELECT`, so `SELECT` aliases are available there.

**Example:**
```sql
SELECT department, COUNT(*) AS total   -- 5. SELECT
FROM employees                         -- 1. FROM
WHERE is_active = TRUE                 -- 2. WHERE
GROUP BY department                    -- 3. GROUP BY
HAVING COUNT(*) > 2                    -- 4. HAVING
ORDER BY total DESC                    -- 6. ORDER BY
LIMIT 3;                               -- 7. LIMIT
```

**Hindi Summary:**
SQL mein hum `SELECT` sabse pehle likhte hain, par database usse pehle `FROM`, `JOIN`, `WHERE`, `GROUP BY` aur `HAVING` chalata hai. Iske baad `SELECT`, phir `ORDER BY`, aur sabse end mein `LIMIT/OFFSET` chalta hai—isi wajah se `WHERE` mein `SELECT` ka alias kaam nahi karta.
