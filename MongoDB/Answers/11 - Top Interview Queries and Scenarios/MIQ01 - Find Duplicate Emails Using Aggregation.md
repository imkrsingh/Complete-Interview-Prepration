# MIQ1. Find Duplicate Emails Using Aggregation

**Interview Answer (Simple):**
To find duplicate emails in MongoDB, I use an aggregation pipeline with `$group` and `$match`. First, I group all documents by `email` and count how many times each email appears using `$sum: 1`. Then I filter with `$match` where `count` is greater than 1, and optionally collect the duplicate document IDs using `$push`.

**Key Points:**
- Stage 1 (`$group`): Group by `_id: "$email"` and compute `count: { $sum: 1 }`.
- Use `ids: { $push: "$_id" }` inside `$group` if you need to inspect or delete duplicates.
- Stage 2 (`$match`): Filter `{ count: { $gt: 1 } }` to keep only duplicates.
- Add `{ $project: { email: "$_id", count: 1, ids: 1, _id: 0 } }` for clean output.

**Example:**
```js
db.users.aggregate([
  { $group: { _id: "$email", count: { $sum: 1 }, ids: { $push: "$_id" } } },
  { $match: { count: { $gt: 1 } } },
  { $project: { email: "$_id", count: 1, ids: 1, _id: 0 } }
]);
```

**Hindi Summary:**
Duplicate emails nikalne ke liye pehle `$group` se email wise count (`$sum: 1`) aur IDs (`$push`) nikalte hain.
Phir `$match` me `count: { $gt: 1 }` laga kar sirf duplicate emails filter kar lete hain.
