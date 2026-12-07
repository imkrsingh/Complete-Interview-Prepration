# MI2. Types of Indexes (Single, Compound, Multikey, Text, TTL, Sparse, Partial)

**Interview Answer (Simple):**
MongoDB offers different index types depending on how you query your data. Single and Compound indexes cover one or multiple fields, while a Multikey index automatically indexes every item inside an array. Text indexes support keyword search, TTL indexes auto-delete expired documents, and Sparse or Partial indexes keep index size small by indexing only matching documents.

**Key Points:**
- **Single / Compound:** Index on 1 field `{ a: 1 }` or multiple `{ a: 1, b: -1 }`.
- **Multikey:** Created automatically when you index an array field.
- **Text:** Enables `$text` search on string content (1 text index per collection).
- **TTL:** Auto-deletes docs after `expireAfterSeconds` (e.g., OTPs, sessions).
- **Sparse vs Partial:** Sparse skips docs missing the field; Partial indexes only docs matching a filter.

**Example:**
```js
// TTL index: auto-delete session after 1 hour (3600s)
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 });

// Partial index: only index active users
db.users.createIndex({ email: 1 }, { partialFilterExpression: { active: true } });
```

**Hindi Summary:**
MongoDB mein zaroorat ke hisaab se alag-alag indexes hote hain: ek field ke liye Single, multiple ke liye Compound, aur arrays ke liye Multikey.
TTL index purane documents ko auto-delete karta hai, aur Partial index sirf unhi documents ko index karta hai jo ek condition match karein.
