# MT1. Single-Document Atomicity vs Multi-Document Transactions

**Interview Answer (Simple):**
In MongoDB, any write operation on a single document is atomic by default, meaning it either succeeds completely or fails completely. Because related data can be embedded in one document, you often do not need a transaction at all. When you must update multiple documents or collections together, like transferring money between two accounts, you use multi-document ACID transactions. They ensure all changes commit together or roll back together if anything fails.

**Key Points:**
- Single-document writes (including nested arrays and subdocuments) are always atomic.
- Embedding related data avoids the overhead of multi-document transactions.
- Multi-document transactions require a replica set or sharded cluster (MongoDB 4.0+ / 4.2+).
- Keep transactions short because long transactions hold locks and hurt performance.

**Example:**
```js
// Single-document atomic update (no transaction needed)
await Account.updateOne(
  { _id: userId, balance: { $gte: 100 } },
  { $inc: { balance: -100 }, $push: { logs: "Withdrew 100" } }
);
```

**Hindi Summary:**
MongoDB me ek single document par koi bhi write operation by default atomic hota hai — ya toh poora hoga ya bilkul nahi. Agar multiple documents ek saath update karne ho (jaise bank transfer), tab multi-document ACID transaction use karte hain taaki sab ek saath commit ya rollback ho.
