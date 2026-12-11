# MF6. Basic CRUD Operations (insert, find, update, delete)

**Interview Answer (Simple):**
CRUD stands for Create, Read, Update, and Delete, which are the four basic operations in MongoDB.
To create documents, we use `insertOne()` or `insertMany()`, and to read them, we use `find()` or `findOne()`.
To modify existing documents, we use `updateOne()` or `updateMany()` with operators like `$set`, and to remove them, we use `deleteOne()` or `deleteMany()`.

**Key Points:**
- Create: `insertOne(doc)` and `insertMany([docs])`.
- Read: `find(filter)` returns a cursor; `findOne(filter)` returns a single document.
- Update: `updateOne(filter, update)` and `updateMany(filter, update)`.
- Delete: `deleteOne(filter)` and `deleteMany(filter)`.

**Example:**
```js
db.users.insertOne({ name: "Ali", age: 25 });
db.users.findOne({ name: "Ali" });
db.users.updateOne({ name: "Ali" }, { $set: { age: 26 } });
db.users.deleteOne({ name: "Ali" });
```

**Hindi Summary:**
MongoDB mein CRUD ka matlab hai Create (`insertOne`/`insertMany`), Read (`find`/`findOne`), Update (`updateOne`/`updateMany`), aur Delete (`deleteOne`/`deleteMany`).
Update karte waqt `$set` jaise operators use karte hain taaki sirf wahi field change ho aur poora document replace na ho.
