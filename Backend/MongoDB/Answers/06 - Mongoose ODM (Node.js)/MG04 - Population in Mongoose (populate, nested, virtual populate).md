# MG4. Population in Mongoose (populate, nested, virtual populate)

**Interview Answer (Simple):**
`populate()` in Mongoose automatically replaces a stored `ObjectId` reference with the actual document from another collection. You can also do **nested populate** to load references inside already populated documents, like loading a post's author and that author's company. **Virtual populate** lets you load child documents from the parent side without storing an array of child IDs on the parent. Behind the scenes, Mongoose runs extra `find()` queries and joins the results in Node.js.

**Key Points:**
- Requires `ref: "ModelName"` on the `ObjectId` field in the schema.
- Basic populate: `Post.find().populate("author", "name email")` (second arg selects fields).
- Nested populate: Pass `{ path: "author", populate: { path: "company" } }`.
- Virtual populate: Uses `ref`, `localField`, and `foreignField` to avoid growing parent arrays.

**Example:**
```js
const posts = await Post.find()
  .populate({ path: "author", select: "name", populate: { path: "team" } });
```

**Hindi Summary:**
`populate()` ek stored `ObjectId` ko dusre collection ke actual document se replace kar deta hai.
Nested populate se hum populated document ke andar ke references bhi ek sath fetch kar sakte hain.
Virtual populate parent mein IDs store kiye bina child documents ko reverse-link karke load karta hai.
