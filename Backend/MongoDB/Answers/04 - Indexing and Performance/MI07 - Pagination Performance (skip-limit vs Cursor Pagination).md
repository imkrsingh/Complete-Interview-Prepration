# MI7. Pagination Performance (skip-limit vs Cursor Pagination)

**Interview Answer (Simple):**
Using `.skip(N).limit(10)` is easy for small pages, but it gets very slow on deep pages because MongoDB still has to scan and throw away all `N` skipped documents. Cursor-based (or keyset) pagination fixes this by using the last seen `_id` or timestamp with `$gt` or `$lt`. Since it jumps directly via an index, page 1000 is just as fast as page 1.

**Key Points:**
- **`skip().limit()`:** Simple for page numbers, but `O(skip + limit)` — slow for deep pages.
- **Cursor pagination:** Uses `{ _id: { $gt: lastId } }` + `.limit(10)` — constant `O(log n)` speed.
- Cursor pagination also prevents duplicate or skipped items when new data is inserted.
- Best for infinite scroll, feeds, and large APIs.

**Example:**
```js
// Slow on page 500: db.posts.find().skip(5000).limit(10)

// Fast cursor pagination using last seen _id
db.posts.find({ _id: { $gt: lastSeenId } }).sort({ _id: 1 }).limit(10);
```

**Hindi Summary:**
`skip().limit()` mein MongoDB ko pehle ke saare skipped documents padh ke discard karne padte hain, isliye bade page numbers par yeh slow ho jaata hai.
Cursor pagination mein hum last item ke `_id` ya timestamp se `$gt` filter lagate hain, jo index se seedhe jump karta hai aur hamesha fast rehta hai.
