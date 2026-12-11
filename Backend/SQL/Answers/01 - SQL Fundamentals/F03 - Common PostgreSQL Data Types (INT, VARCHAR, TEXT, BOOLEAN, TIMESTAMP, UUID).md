# F3. Common PostgreSQL Data Types (INT, VARCHAR, TEXT, BOOLEAN, TIMESTAMP, UUID)

**Interview Answer (Simple):**
PostgreSQL gives us specific data types so each column only stores valid data. We use `INT` for whole numbers, `VARCHAR(n)` or `TEXT` for strings, and `BOOLEAN` for true or false values. For dates and times we use `TIMESTAMP`, and for unique global IDs we use `UUID`.

**Key Points:**
- **INT / INTEGER:** Stores whole numbers; `BIGINT` is used for very large numbers.
- **VARCHAR(n) vs TEXT:** `VARCHAR(n)` limits string length; `TEXT` allows unlimited length (same performance in Postgres).
- **BOOLEAN:** Stores `TRUE`, `FALSE`, or `NULL`.
- **TIMESTAMP:** Stores date and time; `TIMESTAMPTZ` also stores time zone info (recommended).
- **UUID:** A 128-bit universally unique identifier, great for distributed systems and public IDs.

**Example:**
```sql
CREATE TABLE accounts (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  age INT,
  username VARCHAR(50),
  bio TEXT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Hindi Summary:**
PostgreSQL mein har column ka data type fix hota hai taaki galat data save na ho. Numbers ke liye `INT`, text ke liye `VARCHAR` ya `TEXT`, true/false ke liye `BOOLEAN`, date-time ke liye `TIMESTAMP`, aur unique IDs ke liye `UUID` use hota hai.
