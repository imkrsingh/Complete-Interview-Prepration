# N4. Pagination in PostgreSQL with Node.js (Offset vs Keyset)

**Interview Answer (Simple):**
Offset pagination uses `LIMIT` and `OFFSET`, which is simple for small datasets and page numbers, but gets slow on deep pages because PostgreSQL still scans and discards skipped rows. Keyset (cursor) pagination uses a `WHERE` filter on the last seen indexed value like `id` or `created_at`. Keyset pagination stays fast at any depth and avoids duplicate rows when new data is inserted.

**Key Points:**
- Offset (`LIMIT 20 OFFSET 10000`) slows down as offset grows.
- Keyset (`WHERE id > $1 ORDER BY id LIMIT 20`) uses the index directly in constant time.
- Keyset is ideal for infinite scroll, feeds, and large tables.
- Offset is fine when users need to jump directly to page 5 on small tables.

**Example:**
```javascript
// Keyset pagination: pass lastId = 0 for the first page
const { rows } = await pool.query(
  'SELECT id, title FROM posts WHERE id > $1 ORDER BY id ASC LIMIT $2',
  [lastId, 20]
);
const nextCursor = rows.length ? rows[rows.length - 1].id : null;
```

**Hindi Summary:**
Offset pagination (`LIMIT/OFFSET`) bade tables mein deep pages par slow ho jata hai kyunki DB ko purani rows scan karni padti hain. Keyset pagination mein last seen `id` ya date se `WHERE` lagate hain, jo index use karke hamesha fast chalta hai.
