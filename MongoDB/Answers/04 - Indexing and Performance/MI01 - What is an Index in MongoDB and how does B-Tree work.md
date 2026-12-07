# MI1. What is an Index in MongoDB and how does B-Tree work

**Interview Answer (Simple):**
An index in MongoDB is a special data structure that helps the database find documents quickly without scanning the entire collection, just like a book's index. MongoDB stores indexes in a B-Tree (balanced tree) structure where keys are kept in sorted order. When you run a query, MongoDB walks down the B-Tree in a few steps (`O(log n)`) to get the exact disk pointer to the matching document.

**Key Points:**
- Without an index, MongoDB does a `COLLSCAN` (reads every document).
- With an index, it does an `IXSCAN` using a sorted **B-Tree**.
- `_id` has a unique index created automatically on every collection.
- **Trade-off:** Indexes speed up reads, but slow down writes and use extra RAM/disk.

**Example:**
```js
// Create an ascending index on email
db.users.createIndex({ email: 1 });

// Fast B-Tree lookup instead of scanning all users
db.users.find({ email: "a@test.com" });
```

**Hindi Summary:**
Index ek book ke index jaisa hota hai — bina index ke MongoDB ko har document check karna padta hai (`COLLSCAN`), jo slow hota hai.
MongoDB B-Tree use karta hai jisme keys sorted rehti hain, isliye query kuch hi steps mein seedhe document tak pahunch jaati hai.
