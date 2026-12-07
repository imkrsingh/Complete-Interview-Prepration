# M8. What is the difference between updateOne() and findOneAndUpdate()?

**Interview Answer (Simple):**
Both methods update a single matching document atomically, and the main difference is what they return.
`updateOne()` only returns a summary object with counts like `matchedCount` and `modifiedCount`, not the document itself.
`findOneAndUpdate()` actually returns the document — by default the old one, or the updated one if you pass `{ new: true }`.
So use `updateOne()` when you just want to update data quickly, and `findOneAndUpdate()` when you need the updated record back.

**Key Points:**
- `updateOne()` returns **update stats** (`matchedCount`, `modifiedCount`) — faster when you don't need the doc.
- `findOneAndUpdate()` returns the **document** in a single DB round-trip (avoids a second `findOne()`).
- Pass `{ new: true }` to `findOneAndUpdate()` to get the updated document instead of the old one.
- Note: neither method runs `.save()` hooks; they trigger their own query middleware hooks.

**Example:**
```js
const res = await User.updateOne({ _id: id }, { $set: { name: 'Amit' } }); // { modifiedCount: 1 }
const user = await User.findOneAndUpdate(
  { _id: id }, { $set: { name: 'Amit' } }, { new: true }
); // Returns updated user document
```

**Hindi Summary:**
Dono ek document update karte hain, farq return value mein hai: `updateOne()` sirf counts deta hai, document nahi.
`findOneAndUpdate()` `{ new: true }` ke saath directly updated document return karta hai, jisse extra `find` query bachti hai.
