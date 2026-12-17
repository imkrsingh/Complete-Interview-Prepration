# MG7. Difference between updateOne(), updateMany() and findOneAndUpdate()

**Interview Answer (Simple):**
- **`updateOne()`:** Updates **only the first matching document** that matches the filter and returns a status/result object (`matchedCount`, `modifiedCount`), **not** the document itself. Use it when you only need to modify one record and do not need the updated data back.
- **`updateMany()`:** Updates **all matching documents** that match the filter at once and returns the total counts (`matchedCount`, `modifiedCount`), **not** the documents. Use it for bulk updates (e.g., marking all expired users inactive).
- **`findOneAndUpdate()`:** Atomically finds the **first matching document**, updates it, and **returns the actual document**. By default it returns the **original (pre-update)** document; pass `{ new: true }` (Mongoose) or `{ returnDocument: "after" }` (MongoDB driver) to get the **updated** document.

**Quick Comparison:**

| Feature | `updateOne()` | `updateMany()` | `findOneAndUpdate()` |
| :--- | :--- | :--- | :--- |
| **Documents Updated** | First matching document only | All matching documents | First matching document only |
| **Return Value** | Status object (`matchedCount`, `modifiedCount`) | Status object (`matchedCount`, `modifiedCount`) | Actual document (old by default, new with `{ new: true }`) |
| **Supports `sort`** | No | No | Yes (controls which match gets updated) |
| **Schema Validation** | Needs `{ runValidators: true }` | Needs `{ runValidators: true }` | Needs `{ runValidators: true }` |
| **Best Use Case** | Lightweight single update | Bulk status/field updates | API responses, atomic counters, job queues |

**Key Points:**
- **Memory Trick:** `updateOne()` → **first** match; `updateMany()` → **all** matches; `findOneAndUpdate()` → **returns the document**.
- **Middleware & Validation:** All three methods bypass Mongoose `save()` middleware (`pre('save')` does **not** run) and skip schema validation unless you pass `{ runValidators: true }`.
- **Atomicity & Performance:** `updateOne()` is slightly lighter when you don't need the document back. `findOneAndUpdate()` is atomic (find + modify in one step), preventing race conditions in counters, inventory deduction, or claiming tasks.
- **Upsert Support:** All three support `{ upsert: true }` to insert a document if no match is found.

**Example:**
```js
// 1. updateOne(): updates only the first matching user, returns counts
const res1 = await User.updateOne(
  { _id: id },
  { $set: { role: "admin" } },
  { runValidators: true }
);
// res1 -> { acknowledged: true, matchedCount: 1, modifiedCount: 1 }

// 2. updateMany(): updates all matching users
const res2 = await User.updateMany(
  { isVerified: false },
  { $set: { status: "pending" } }
);
// res2 -> { acknowledged: true, matchedCount: 12, modifiedCount: 12 }

// 3. findOneAndUpdate(): updates atomically and returns the updated document
const updatedUser = await User.findOneAndUpdate(
  { _id: id },
  { $inc: { logins: 1 } },
  { new: true, runValidators: true }
);
// updatedUser -> { _id: ..., logins: 6, ... }
```

**Hindi Summary:**
- **`updateOne()`** sirf **pehla matching document** update karta hai aur sirf status counts (`matchedCount`, `modifiedCount`) return karta hai, actual document nahi deta.
- **`updateMany()`** filter se match hone wale **saare documents** ek saath update karta hai aur counts return karta hai.
- **`findOneAndUpdate()`** ek atomic operation me pehla matching document update karke **poora document wapas return** karta hai (`{ new: true }` lagane par updated document milta hai, warna purana milta hai).
Teeno me `save()` hook nahi chalta, isliye validation ke liye `{ runValidators: true }` pass karna zaroori hai.
