# J4. ENUM and UUID in PostgreSQL

**Interview Answer (Simple):**
An `ENUM` is a custom data type with a fixed list of allowed values, like order statuses (`pending`, `paid`, `shipped`). It prevents invalid values and uses very little storage space. A `UUID` is a 128-bit universally unique identifier used as a primary key when you want globally unique IDs without a central counter, such as in distributed systems.

**Key Points:**
- `ENUM` enforces valid values at the database level and stores them internally as compact 4-byte integers.
- Adding a new `ENUM` value is easy (`ALTER TYPE ... ADD VALUE`), but removing or renaming values is harder.
- `UUID` avoids ID collisions across microservices and hides sequential record counts from users.
- PostgreSQL 13+ has built-in `gen_random_uuid()` to generate UUID v4 without extensions.

**Example:**
```sql
CREATE TYPE order_status AS ENUM ('pending', 'paid', 'shipped');
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    status order_status NOT NULL DEFAULT 'pending'
);
```

**Hindi Summary:**
`ENUM` ek fixed list hoti hai allowed values ki, jisse galat data insert nahi ho pata aur space kam lagta hai.
`UUID` ek 128-bit unique ID hai jo distributed systems me primary key ke liye use hoti hai taaki IDs clash na karein.
PostgreSQL 13+ me `gen_random_uuid()` built-in milta hai.
