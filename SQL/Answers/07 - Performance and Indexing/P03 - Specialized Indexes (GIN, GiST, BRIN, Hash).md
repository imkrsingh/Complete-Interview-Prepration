# P3. Specialized Indexes (GIN, GiST, BRIN, Hash)

**Interview Answer (Simple):**
Besides B-Tree, PostgreSQL provides specialized indexes for specific data types and workloads. GIN is used for composite values like JSONB, arrays, and full-text search. GiST is used for geometric, spatial (PostGIS), and range types. BRIN stores min/max summaries per block for huge append-only tables, and Hash only supports fast equality (`=`) checks.

**Key Points:**
- **GIN (Generalized Inverted Index):** Best for `JSONB`, `TEXT[]` arrays, and `tsvector` full-text search.
- **GiST (Generalized Search Tree):** Best for locations/PostGIS, overlapping ranges, and nearest-neighbor search.
- **BRIN (Block Range Index):** Tiny index for massive time-series or log tables ordered by insert time.
- **Hash:** Supports only `=` comparisons; smaller than B-Tree for very long strings.

**Example:**
```sql
-- GIN index on a JSONB column
CREATE INDEX idx_events_payload ON events USING GIN (payload);
-- BRIN index on a huge time-series table
CREATE INDEX idx_logs_created_brin ON logs USING BRIN (created_at);
```

**Hindi Summary:**
B-Tree ke alawa PostgreSQL mein special kaam ke liye alag indexes hote hain.
**GIN** `JSONB`, arrays aur full-text search ke liye, **GiST** geo/location aur range data ke liye use hota hai.
**BRIN** bahut badi time-series tables ke liye chhota index banata hai, aur **Hash** sirf `=` ke liye hota hai.
