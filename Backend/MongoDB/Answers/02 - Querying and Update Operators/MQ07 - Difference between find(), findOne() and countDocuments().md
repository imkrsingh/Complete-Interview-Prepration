# MQ7. Difference between find(), findOne() and countDocuments()

**Interview Answer (Simple):**
`find()` searches a collection and returns a cursor to all matching documents, which you can iterate over, sort, or limit.
`findOne()` returns only the first matching document directly as a plain object (or `null` if none match), so you cannot chain `.sort()` or `.limit()` on it.
`countDocuments()` does not return documents at all; it returns the exact integer count of documents matching the filter.

**Key Points:**
- `find(filter)`: Returns a Cursor (lazy, supports `.sort()`, `.skip()`, `.limit()`, `.toArray()`).
- `findOne(filter)`: Returns a single document or `null` immediately (no cursor chaining).
- `countDocuments(filter)`: Returns an exact integer count of matching documents.
- Use `estimatedDocumentCount()` instead of `countDocuments({})` when you want a fast total count using collection metadata.

**Example:**
```js
const cursor = db.users.find({ active: true }).limit(5);
const firstUser = db.users.findOne({ email: "a@b.com" });
const totalActive = db.users.countDocuments({ active: true });
```

**Hindi Summary:**
`find()` saare matching documents ka ek cursor deta hai jisme `.sort()` ya `.limit()` laga sakte hain, jabki `findOne()` seedha pehla matching document (ya `null`) return karta hai.
`countDocuments()` documents return karne ke bajaye sirf matching documents ki exact ginti (number) return karta hai.
