# M4. What is Indexing in MongoDB?

**Interview Answer (Simple):**
An index is a sorted data structure (B-tree) that helps MongoDB find documents fast without reading the whole collection.
Without an index, MongoDB checks every document one by one, which is called a collection scan (`COLLSCAN`).
With an index, it jumps straight to matching records (`IXSCAN`), just like using the index page of a book.
The trade-off is that indexes make reads much faster, while writes become slightly slower because the index also updates.

**Key Points:**
- Turns slow `COLLSCAN` (`O(n)`) into fast `IXSCAN` (`O(log n)`).
- `_id` is indexed automatically; add indexes on fields you filter or sort often.
- Common types: **Single-field**, **Compound**, **Unique**, **Text**, and **TTL** (auto-delete expired docs).
- Avoid over-indexing — every index uses extra RAM/disk and slows down inserts and updates.

**Example:**
```js
userSchema.index({ email: 1 }, { unique: true }); // Unique index
otpSchema.index({ createdAt: 1 }, { expireAfterSeconds: 300 }); // Auto-delete after 5 min
```

**Hindi Summary:**
Index ek B-tree structure hai jo MongoDB ko bina poora collection scan kiye fast data dhoondhne deta hai.
Reads bahut fast ho jaate hain, lekin zyada indexes se writes thode slow hote hain aur extra storage lagta hai.
