# MQ8. Pattern Matching with $regex (Case-Insensitive Search and Index Impact)

**Interview Answer (Simple):**
In MongoDB, `$regex` is used for pattern matching in string fields—similar to SQL's `LIKE` and `ILIKE`. By adding `$options: "i"`, `$regex` performs a case-insensitive search. For performance, an anchored prefix regex like `/^abc/` can use a B-Tree index, whereas unanchored patterns like `/abc/` or case-insensitive `/^abc/i` generally cannot use a standard index efficiently and trigger a `COLLSCAN`.

**Key Points:**
- **Case-Sensitive vs Case-Insensitive:** Default `$regex` is case-sensitive; pass `$options: "i"` (or `/pattern/i`) for case-insensitive matching.
- **Index Usage:**
  - **Fast (`IXSCAN`):** Case-sensitive prefix regex `/^rahul/` uses an index on that field.
  - **Slow (`COLLSCAN`):** Leading-wildcard `/rahul/` or case-insensitive `/^rahul/i` scans all index keys or documents.
- **Production Alternatives:** For case-insensitive exact/prefix search, store a normalized lowercase field (or use a case-insensitive **collation** `{ locale: "en", strength: 2 }`). For full-text search, use a `$text` index or **Atlas Search** instead of `$regex`.
- **Security Tip:** Always escape user input before passing it to `$regex` to prevent **ReDoS** (Regular Expression Denial of Service).

**Example:**
```javascript
// Starts with 'Mac' (case-sensitive — can use index)
db.products.find({ name: { $regex: "^Mac" } });

// Contains 'apple' (case-insensitive — like SQL ILIKE '%apple%')
db.products.find({ brand: { $regex: "apple", $options: "i" } });

// Better for production: case-insensitive collation with index
db.products.find({ brand: "apple" }).collation({ locale: "en", strength: 2 });
```

**Hindi Summary:**
MongoDB mein SQL ke `LIKE`/`ILIKE` jaisa pattern matching `$regex` se hota hai (`$options: "i"` lagane par case-insensitive ho jaata hai). Dhyan rakhein ki sirf case-sensitive prefix regex (`^abc`) hi standard index use kar paata hai; `i` flag ya beech ka word search karne par `COLLSCAN` hota hai, isliye production mein lowercase field, collation, ya `$text`/Atlas Search use karte hain.
