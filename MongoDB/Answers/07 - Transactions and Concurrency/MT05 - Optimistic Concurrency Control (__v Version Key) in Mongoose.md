# MT5. Optimistic Concurrency Control (__v Version Key) in Mongoose

**Interview Answer (Simple):**
Optimistic Concurrency Control prevents two users from accidentally overwriting each other's updates without using heavy database locks. Mongoose adds a `__v` version field to every document, and when `optimisticConcurrency: true` is enabled in the schema, every `save()` checks that `__v` in the database still matches the version you loaded. If someone else updated the document first, `__v` has changed and Mongoose throws a `VersionError` so you can reload or retry.

**Key Points:**
- By default, Mongoose only uses `__v` for array modifications unless `optimisticConcurrency: true` is set.
- On `save()`, Mongoose runs an internal update with `{ _id, __v }` and increments `__v` by 1.
- A `VersionError` tells your app the document is stale and needs to be re-read or merged.
- Note that `findOneAndUpdate` and `updateOne` bypass `save()`, so they do not check `__v` automatically.

**Example:**
```js
const accountSchema = new mongoose.Schema(
  { balance: Number },
  { optimisticConcurrency: true }
);
const acc = await Account.findById(id); // loads __v: 0
acc.balance -= 50;
await acc.save(); // fails with VersionError if __v changed in DB
```

**Hindi Summary:**
Optimistic Concurrency Control bina lock lagaye concurrent updates se data overwrite hone se bachata hai. Schema me `optimisticConcurrency: true` set karne par Mongoose `save()` ke waqt `__v` version check karta hai — agar beech me kisi aur ne update kar diya toh `VersionError` throw hota hai.
