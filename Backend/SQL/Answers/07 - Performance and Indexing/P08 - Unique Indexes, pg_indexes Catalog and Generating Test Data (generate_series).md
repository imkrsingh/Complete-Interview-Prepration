# P8. Unique Indexes, pg_indexes Catalog and Generating Test Data (generate_series)

**Interview Answer (Simple):**
A `UNIQUE INDEX` enforces that no two rows have the same value(s) in the indexed column(s) while also speeding up lookups (PostgreSQL automatically creates one behind a `UNIQUE` constraint). To inspect all indexes on a table, we query PostgreSQL's `pg_indexes` system catalog. When benchmarking index performance locally, `generate_series()` lets us quickly insert tens of thousands of realistic test rows.

**Key Points:**
- **`CREATE UNIQUE INDEX`:** Prevents duplicate values and speeds up point lookups. Fails if duplicate data already exists (check first with `GROUP BY ... HAVING COUNT(*) > 1`). Multiple `NULL` values are allowed by default unless `NULLS NOT DISTINCT` (PostgreSQL 15+) is specified.
- **`pg_indexes` System Catalog:** Shows `schemaname`, `tablename`, `indexname`, and `indexdef` (exact `CREATE INDEX` statement) for every index.
- **`generate_series(start, stop)`:** PostgreSQL set-returning function used to generate bulk test data (e.g., 50,000 rows) so `EXPLAIN ANALYZE` shows realistic Seq Scan vs Index Scan differences.

**Example:**
```sql
-- 1. Generate 50,000 test rows for index benchmarking
INSERT INTO gadgets (name, brand, price)
SELECT
    'Gadget ' || i,
    (ARRAY['Apple', 'Samsung', 'Dell', 'Sony'])[floor(random() * 4 + 1)],
    floor(random() * 100000 + 5000)
FROM generate_series(1, 50000) AS i;

-- 2. Check for duplicates before creating a Unique Index
SELECT name, COUNT(*) FROM gadgets GROUP BY name HAVING COUNT(*) > 1;
CREATE UNIQUE INDEX idx_unique_name ON gadgets(name);

-- 3. Inspect all indexes on a table
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'gadgets';
```

**Hindi Summary:**
`UNIQUE INDEX` duplicate values rokta hai aur fast lookup deta hai (pehle `GROUP BY ... HAVING COUNT(*) > 1` se duplicates check kar sakte hain). Table ke saare indexes dekhne ke liye `pg_indexes` view query karte hain, aur performance testing ke liye `generate_series()` se hazaron dummy rows turant insert kar sakte hain.
