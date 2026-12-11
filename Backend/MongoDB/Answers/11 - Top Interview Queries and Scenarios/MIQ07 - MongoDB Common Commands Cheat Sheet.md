# MIQ7. MongoDB Common Commands Cheat Sheet

**Interview Answer (Simple):**
In interviews, knowing the core `mongosh` and CRUD commands helps you write queries quickly on a whiteboard. We use `show dbs` and `use <db>` to switch databases, and `db.<col>` methods like `find`, `insertOne`, `updateOne`, `deleteOne`, and `aggregate` for data operations. For performance, `createIndex`, `getIndexes`, and `explain("executionStats")` are the most important commands to remember.

**Key Points:**
- Navigation: `show dbs`, `use appdb`, `show collections`, `db.users.countDocuments()`.
- Read & Write: `find().sort().limit()`, `insertOne()`, `updateOne({ _id }, { $set })`, `deleteOne()`.
- Indexes & Debug: `createIndex({ email: 1 }, { unique: true })`, `getIndexes()`, `explain("executionStats")`.
- Aggregation stages: `$match`, `$group`, `$sort`, `$project`, `$lookup`, `$unwind`, `$facet`.

**Example:**
```js
db.users.find({ role: "admin" }, { name: 1, email: 1 }).sort({ createdAt: -1 }).limit(10);
db.users.updateOne({ _id: id }, { $set: { active: true }, $inc: { logins: 1 } });
db.users.createIndex({ email: 1 }, { unique: true });
db.users.getIndexes();
```

**Hindi Summary:**
Interview me basic `mongosh` commands jaise `use db`, `find`, `updateOne`, `aggregate` aur `createIndex` yaad rakhna helpful hota hai.
Performance ke liye `getIndexes()` aur `.explain("executionStats")` sabse zyada pooche jaate hain.
