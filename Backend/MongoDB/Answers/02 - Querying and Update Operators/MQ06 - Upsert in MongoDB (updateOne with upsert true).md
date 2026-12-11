# MQ6. Upsert in MongoDB (updateOne with upsert true)

**Interview Answer (Simple):**
Upsert stands for "update or insert," and you enable it by passing `{ upsert: true }` as an option to `updateOne()` or `updateMany()`.
If MongoDB finds a document matching the filter, it updates that document normally.
If no matching document exists, MongoDB automatically creates and inserts a new document combining the filter fields and the update operators.

**Key Points:**
- Enabled with `{ upsert: true }` as the third argument to `updateOne()` or `updateMany()`.
- Prevents race conditions compared to manually checking `findOne()` then `insertOne()`.
- Can be combined with `$setOnInsert` to set fields only when a new document is created.
- Returns `upsertedId` in the result when a new document is inserted.

**Example:**
```js
db.pageViews.updateOne(
  { page: "/home" },
  { $inc: { count: 1 }, $setOnInsert: { createdAt: new Date() } },
  { upsert: true }
);
```

**Hindi Summary:**
Upsert ka matlab hai "update ya insert": agar filter se document mil gaya toh update hoga, warna naya document insert ho jayega.
Isse `{ upsert: true }` option se use karte hain, aur `$setOnInsert` se sirf naye insert ke time ke fields set kar sakte hain.
