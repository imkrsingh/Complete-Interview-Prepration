# MF6. Basic CRUD Operations (insert, find, update, delete)

**Interview Answer (Simple):**
CRUD stands for **Create, Read, Update, and Delete** — the four fundamental operations in MongoDB:
- **Create:** `insertOne()` adds a **single document**, while `insertMany()` adds **multiple documents** at once. *(Legacy `insert()` is deprecated in modern `mongosh`.)*
- **Read:** `find()` returns **all matching documents** (as a cursor you can sort/limit), while `findOne()` returns **only the first matching document** (or `null`).
- **Update:** `updateOne()` updates **only the first matching document**, while `updateMany()` updates **all matching documents** matching the filter.
- **Delete:** `deleteOne()` removes **only the first matching document**, while `deleteMany()` removes **all matching documents**.

**Key Points:**
- **Always use update operators (`$set`, `$inc`, `$push`):** Passing fields without `$set` in older `update()` calls replaced the whole document; modern `updateOne()`/`updateMany()` require atomic operators like `$set`.
- **Memory Trick:**
  - `One` (`insertOne`, `findOne`, `updateOne`, `deleteOne`) → acts on **1 / first** matching document.
  - `Many` / `find` (`insertMany`, `find`, `updateMany`, `deleteMany`) → acts on **multiple / all** matching documents.
- **Return Values:** `insertOne`/`insertMany` return inserted `_id`(s); `updateOne`/`updateMany` return `{ matchedCount, modifiedCount }`; `deleteOne`/`deleteMany` return `{ deletedCount }`.
- **Safety Tip:** Never pass an empty filter `{}` to `deleteMany({})` unless you intentionally want to wipe the entire collection.

**Example:**
```js
// CREATE
db.users.insertOne({ name: "Ali", age: 25, status: "active" });
db.users.insertMany([
  { name: "Sara", age: 22, status: "active" },
  { name: "Raj", age: 28, status: "inactive" }
]);

// READ
db.users.find({ status: "active" });     // returns all matching documents
db.users.findOne({ name: "Ali" });       // returns only the first match

// UPDATE
db.users.updateOne({ name: "Ali" }, { $set: { age: 26 } });
db.users.updateMany({ age: { $lt: 25 } }, { $set: { tag: "junior" } });

// DELETE
db.users.deleteOne({ name: "Ali" });
db.users.deleteMany({ status: "inactive" });
```

**Hindi Summary:**
MongoDB me CRUD ke 4 basic operations hote hain:
- **Create:** `insertOne()` ek document add karta hai aur `insertMany()` ek saath multiple documents add karta hai.
- **Read:** `find()` saare matching documents deta hai aur `findOne()` sirf pehla matching document deta hai.
- **Update:** `updateOne()` sirf pehle matching document ko update karta hai aur `updateMany()` saare matching documents ko update karta hai (`$set` operator ke saath).
- **Delete:** `deleteOne()` sirf pehla matching document delete karta hai aur `deleteMany()` saare matching documents delete karta hai.
