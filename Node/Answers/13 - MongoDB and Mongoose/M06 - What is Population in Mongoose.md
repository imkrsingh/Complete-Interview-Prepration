# M6. What is Population in Mongoose?

**Interview Answer (Simple):**
Population is Mongoose's way of replacing a stored `ObjectId` reference with the actual document from another collection.
For example, if a Post only stores the author's `userId`, calling `.populate('author')` fetches the full User details automatically.
Under the hood, MongoDB does not do a native SQL join here — Mongoose runs an extra query behind the scenes and merges the data.
You can also pass field names to `.populate()` so you only fetch what you need, like just the author's `name`.

**Key Points:**
- Needs `ref: 'ModelName'` on an `ObjectId` field in the schema.
- Works at the application level by running a second `$in` query in Mongoose (not a single DB join).
- Always limit fields (`.populate('author', 'name email')`) to avoid fetching sensitive or heavy data.
- For heavy reporting or filtering by joined fields, MongoDB's `$lookup` aggregation is usually better.

**Example:**
```js
// postSchema has: author: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }
const post = await Post.findById(id)
  .populate('author', 'name email')
  .lean();
```

**Hindi Summary:**
Population ek saved `ObjectId` reference ko doosre collection ke actual document se replace kar deta hai.
Mongoose background mein ek extra query chalake data merge karta hai, isliye zaroori fields hi select karne chahiye.
