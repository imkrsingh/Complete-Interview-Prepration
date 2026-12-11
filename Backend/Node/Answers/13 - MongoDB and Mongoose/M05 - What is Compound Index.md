# M5. What is Compound Index?

**Interview Answer (Simple):**
A compound index is a single index built on two or more fields together in a specific order.
It speeds up queries that filter or sort by multiple fields at the same time.
Field order matters a lot because MongoDB can only use the index if your query starts with the leftmost prefix fields.
A good rule of thumb for ordering fields is **ESR**: Equality fields first, Sort fields second, and Range fields last.

**Key Points:**
- Created with multiple fields, e.g. `{ userId: 1, status: 1, createdAt: -1 }` (`1` = ascending, `-1` = descending).
- **Prefix rule:** an index on `(a, b, c)` helps queries on `(a)`, `(a, b)`, and `(a, b, c)`, but not `(b)` alone.
- **ESR rule:** put **E**quality filters first, **S**ort fields next, and **R**ange filters (`$gt`, `$lt`) last.
- One well-designed compound index can replace multiple separate single-field indexes.

**Example:**
```js
// Query: find({ status: 'paid', amount: { $gte: 100 } }).sort({ createdAt: -1 })
orderSchema.index({ status: 1, createdAt: -1, amount: 1 }); // Equality -> Sort -> Range
```

**Hindi Summary:**
Compound index do ya zyada fields par ek saath banta hai aur multi-field queries ko fast karta hai.
Isme field order zaroori hai: query mein leftmost prefix hona chahiye aur best order ESR (Equality, Sort, Range) hota hai.
