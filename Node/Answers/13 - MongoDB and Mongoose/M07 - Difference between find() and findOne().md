# M7. What is the difference between find() and findOne()?

**Interview Answer (Simple):**
`find()` searches for all documents that match a condition and always returns an array.
`findOne()` stops at the very first matching document and returns a single object, or `null` if nothing matches.
Use `find()` when you want a list of items, and use `findOne()` when you only expect one record, like checking a user by email.
If `find()` finds no matches, it returns an empty array `[]`, which is truthy in JavaScript, whereas `findOne()` returns `null`.

**Key Points:**
- `find()` returns an **array** (`[]` if empty); `findOne()` returns a **single document** (`null` if not found).
- `findOne()` stops scanning as soon as it finds the first match (like `find().limit(1)`).
- `find()` is great for lists with `.sort()`, `.skip()`, and `.limit()`.
- Watch out: `if (users)` is always true for `find()` because `[]` is truthy — check `users.length` instead.

**Example:**
```js
const admins = await User.find({ role: 'admin' }).limit(10); // Array: [...] or []
const user = await User.findOne({ email: 'a@x.com' });       // Object or null
```

**Hindi Summary:**
`find()` saare matching documents ka array return karta hai (match na mile toh `[]`), aur `findOne()` sirf pehla document return karta hai (na mile toh `null`).
List ke liye `find()` use karein aur single record (jaise email lookup) ke liye `findOne()`.
