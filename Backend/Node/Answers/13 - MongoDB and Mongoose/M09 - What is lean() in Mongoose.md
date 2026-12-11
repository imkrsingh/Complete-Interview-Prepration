# M9. What is lean() in Mongoose?

**Interview Answer (Simple):**
Normally, Mongoose converts database results into heavy Mongoose Documents that include methods like `.save()`, getters, and change tracking.
When you add `.lean()` to a query, Mongoose skips all that wrapping and returns plain, lightweight JavaScript objects.
This makes read queries much faster and uses a lot less memory on your Node.js server.
You should use `.lean()` on read-only `GET` APIs, and skip it when you plan to edit the document and call `.save()`.

**Key Points:**
- Returns **plain JS objects** instead of Mongoose Document instances.
- Skips hydration, `.save()`, instance methods, virtuals, getters, and dirty tracking (`isModified`).
- **Faster response times and lower RAM usage**, especially for large lists.
- Ideal for `GET` endpoints where you just send JSON straight to the client.

**Example:**
```js
const posts = await Post.find({ published: true })
  .select('title createdAt')
  .lean(); // Plain JS objects — no .save(), much faster
```

**Hindi Summary:**
`.lean()` Mongoose ko bolta hai ki heavy Document wrapper mat banao, seedha plain JavaScript object return karo.
Isse read queries fast hoti hain aur memory bachti hai, bas `.save()` aur virtuals kaam nahi karte.
