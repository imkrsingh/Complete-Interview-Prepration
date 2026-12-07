# MI4. ESR Rule (Equality, Sort, Range) for Compound Indexes

**Interview Answer (Simple):**
The ESR rule is a best practice for ordering fields inside a compound index: Equality first, Sort second, and Range last. Putting Equality fields first narrows down the data immediately, Sort next lets MongoDB return results already sorted without an in-memory sort, and Range last scans the remaining range cleanly. Following ESR avoids slow `SORT` stages and reduces the number of index keys scanned.

**Key Points:**
- **E (Equality):** Exact match fields (`status: "paid"`), placed first.
- **S (Sort):** Fields in `.sort({ createdAt: -1 })`, placed second.
- **R (Range):** Operators like `$gt`, `$lt`, `$in`, placed last.
- Putting Range before Sort forces MongoDB to sort results in memory.

**Example:**
```js
// Query: find({ status: "paid", total: { $gt: 500 } }).sort({ createdAt: -1 })
// Index order: Equality (status) -> Sort (createdAt) -> Range (total)
db.orders.createIndex({ status: 1, createdAt: -1, total: 1 });
```

**Hindi Summary:**
ESR rule compound index mein fields ka sahi order batata hai: pehle Equality (`=`), phir Sort, aur aakhir mein Range (`$gt`, `$lt`).
Is order se MongoDB ko memory mein alag se sorting nahi karni padti aur query bahut fast ho jaati hai.
