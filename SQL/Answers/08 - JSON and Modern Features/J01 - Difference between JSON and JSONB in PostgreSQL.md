# J1. Difference between JSON and JSONB in PostgreSQL

**Interview Answer (Simple):**
PostgreSQL has two data types for storing JSON data: `JSON` and `JSONB`. `JSON` stores the exact text you insert, so it is fast to write but slow to query because PostgreSQL must parse it every time. `JSONB` stores data in a binary format, which takes slightly more time to write but is much faster to query and supports indexing. In most production apps, `JSONB` is the recommended choice.

**Key Points:**
- `JSON` keeps exact formatting, whitespace, and duplicate keys; `JSONB` removes extra spaces and duplicate keys.
- `JSONB` supports GIN indexes for fast key/value lookups; `JSON` does not.
- `JSONB` is faster for reading and filtering, while `JSON` is slightly faster for pure inserts.
- Use `JSON` only if you need to preserve the exact original text order or formatting.

**Example:**
```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    raw_meta JSON,
    details JSONB
);
INSERT INTO products (raw_meta, details)
VALUES ('{"name": "Book"}', '{"name": "Book", "price": 20}');
```

**Hindi Summary:**
`JSON` data ko exact text ke roop me save karta hai, isliye insert fast hota hai par search slow.
`JSONB` data ko binary format me save karta hai, jisse reading bahut fast hoti hai aur index bhi lagta hai.
Real projects me lagbhag hamesha `JSONB` use kiya jata hai.
