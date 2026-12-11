# MG7. Difference between updateOne() and findOneAndUpdate()

**Interview Answer (Simple):**
`updateOne()` updates the first matching document and returns only a status object with counts like `matchedCount` and `modifiedCount`. `findOneAndUpdate()` updates the document and returns the actual document itself. Use `updateOne()` when you do not need the updated record back, because it is slightly lighter. Use `findOneAndUpdate()` with `{ new: true }` when your API needs to send the updated document in the response.

**Key Points:**
- `updateOne()`: Returns `{ acknowledged, matchedCount, modifiedCount }`, not the document.
- `findOneAndUpdate()`: Returns the document (pass `{ returnDocument: "after" }` or `{ new: true }` for updated version).
- Both bypass `save()` middleware; pass `{ runValidators: true }` to enforce schema validation.
- `findOneAndUpdate()` is atomic—great for counters, queues, or claiming tasks safely.

**Example:**
```js
await User.updateOne({ _id: id }, { $set: { role: "admin" } });
const updated = await User.findOneAndUpdate(
  { _id: id }, { $inc: { logins: 1 } }, { new: true, runValidators: true }
);
```

**Hindi Summary:**
`updateOne()` document update karke sirf counts (`modifiedCount`) return karta hai, actual document nahi deta.
`findOneAndUpdate()` atomic update karta hai aur `{ new: true }` ke sath updated document wapas return karta hai.
Dono mein schema validation chalane ke liye `{ runValidators: true }` pass karna zaroori hota hai.
