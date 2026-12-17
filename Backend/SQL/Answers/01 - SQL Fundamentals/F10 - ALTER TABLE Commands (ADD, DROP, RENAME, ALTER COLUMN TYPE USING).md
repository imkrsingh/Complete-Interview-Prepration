# F10. ALTER TABLE Commands (ADD, DROP, RENAME, ALTER COLUMN TYPE USING)

**Interview Answer (Simple):**
`ALTER TABLE` is a DDL (Data Definition Language) command used to modify the structure of an existing table without deleting its data. You can add or drop columns, rename columns or constraints, and change a column's data type—in PostgreSQL, using the `USING` clause when explicit conversion is needed.

**Key Points:**
- **`ADD COLUMN` / `DROP COLUMN`:** Adds a new column (optionally with `DEFAULT` or `NOT NULL`) or removes an existing column.
- **`RENAME COLUMN` / `RENAME CONSTRAINT`:** Renames a column or a named constraint (like a foreign key) cleanly.
- **`ALTER COLUMN ... TYPE ... USING`:** Changes a column's data type. If PostgreSQL cannot implicitly cast old values (e.g., `VARCHAR` to `INT`), pass `USING col::INT`.
- **Production Caution:** `ALTER TABLE` acquires an `ACCESS EXCLUSIVE` lock briefly. In PostgreSQL 11+, adding a column with a constant `DEFAULT` is instant (metadata-only), whereas rewriting a column's `TYPE` locks and rewrites the whole table.

**Example:**
```sql
-- Add and drop a column
ALTER TABLE cars ADD COLUMN color VARCHAR(50);
ALTER TABLE cars DROP COLUMN color;

-- Rename a column and a constraint
ALTER TABLE cars RENAME COLUMN car_brand TO brand;
ALTER TABLE appointments RENAME CONSTRAINT appointments_doctor_id_fkey TO fk_appointments_doctors;

-- Change data type with explicit USING cast in PostgreSQL
ALTER TABLE cars ALTER COLUMN year TYPE VARCHAR(4);
ALTER TABLE cars ALTER COLUMN year TYPE INT USING year::INT;
```

**Hindi Summary:**
`ALTER TABLE` se hum existing table ka structure bina data delete kiye badal sakte hain—jaise naya column add/drop karna, column ya constraint rename karna, aur data type change karna. PostgreSQL mein `VARCHAR` se `INT` jaise type change ke liye `USING col::INT` lagana padta hai.
