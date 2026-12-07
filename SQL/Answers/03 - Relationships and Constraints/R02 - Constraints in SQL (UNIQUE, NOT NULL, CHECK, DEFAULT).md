# R2. Constraints in SQL (UNIQUE, NOT NULL, CHECK, DEFAULT)

**Interview Answer (Simple):**
Constraints are rules we put on table columns so the database automatically blocks bad or incomplete data. `NOT NULL` ensures a column cannot be left empty, and `UNIQUE` prevents duplicate values. `CHECK` verifies that a value meets a specific condition, while `DEFAULT` fills in a fallback value if none is provided during `INSERT`.

**Key Points:**
- **NOT NULL:** Guarantees the column always has a value.
- **UNIQUE:** Ensures all values in the column are different (allows multiple `NULL`s in SQL).
- **CHECK:** Enforces custom rules like `age >= 18` or `price > 0`.
- **DEFAULT:** Automatically inserts a preset value when a column is omitted in `INSERT`.

**Example:**
```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  sku VARCHAR(30) UNIQUE NOT NULL,
  price NUMERIC(10, 2) CHECK (price > 0),
  in_stock BOOLEAN DEFAULT TRUE
);
```

**Hindi Summary:**
Constraints woh rules hain jo galat data ko table mein save hone se rokte hain. `NOT NULL` khali value rokta hai, `UNIQUE` duplicate rokta hai, `CHECK` condition verify karta hai (jaise `price > 0`), aur `DEFAULT` value na dene par automatic default set kar deta hai.
