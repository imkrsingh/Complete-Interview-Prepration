# MT2. How MongoDB ACID Transactions Work in Mongoose

**Interview Answer (Simple):**
In Mongoose, you run an ACID transaction by starting a `ClientSession` with `mongoose.startSession()`. Inside a transaction, you pass that `{ session }` option to every read and write query so they all run as one unit. The easiest and safest way is `session.withTransaction()`, which automatically commits on success, aborts on error, and retries transient failures.

**Key Points:**
- Always pass `{ session }` to every Mongoose operation (`save`, `find`, `updateOne`, etc.) inside the transaction.
- `session.withTransaction()` handles commit, abort, and automatic retries for transient errors.
- Manual flow uses `startTransaction()`, `commitTransaction()`, and `abortTransaction()` in `try/catch`.
- Always call `session.endSession()` in a `finally` block to free server resources.

**Example:**
```js
const session = await mongoose.startSession();
try {
  await session.withTransaction(async () => {
    await Account.updateOne({ _id: fromId }, { $inc: { balance: -100 } }, { session });
    await Account.updateOne({ _id: toId }, { $inc: { balance: 100 } }, { session });
  });
} finally {
  await session.endSession();
}
```

**Hindi Summary:**
Mongoose me transaction chalane ke liye `mongoose.startSession()` se session banate hain aur har query me `{ session }` pass karte hain. `session.withTransaction()` sabse safe tarika hai kyunki yeh khud commit, rollback aur retry handle kar leta hai, aur end me `endSession()` zaroor call karte hain.
