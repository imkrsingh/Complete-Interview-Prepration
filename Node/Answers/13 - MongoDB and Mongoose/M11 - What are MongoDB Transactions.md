# M11. What are MongoDB Transactions?

**Interview Answer (Simple):**
MongoDB transactions let you group multiple reads and writes across different documents or collections into one all-or-nothing operation.
If every operation succeeds, everything is saved together; if any single step fails, all changes are rolled back.
Updating a single document in MongoDB is already atomic, so you only need transactions for multi-document updates like a bank transfer.
Also, MongoDB transactions only work on a Replica Set or sharded cluster, not on a standalone single server.

**Key Points:**
- Provides **ACID** guarantees across multiple documents and collections.
- Single-document writes are **already atomic** — only use transactions when multiple docs must stay in sync.
- Requires a **Replica Set** (or sharded cluster) and a `ClientSession` (`startSession()`).
- Always pass `{ session }` into every query inside the transaction, or it runs outside it.

**Example:**
```js
const session = await mongoose.startSession();
await session.withTransaction(async () => {
  await Account.updateOne({ _id: from }, { $inc: { balance: -100 } }, { session });
  await Account.updateOne({ _id: to }, { $inc: { balance: 100 } }, { session });
});
await session.endSession();
```

**Hindi Summary:**
Transaction ek se zyada documents ya collections par all-or-nothing (ACID) updates karne ke liye hota hai.
Single document update pehle se atomic hota hai, aur transactions chalane ke liye Replica Set zaroori hota hai.
