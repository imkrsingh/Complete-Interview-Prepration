# MQ4. Update Operators ($set, $unset, $inc, $push, $pull, $addToSet)

**Interview Answer (Simple):**
Update operators modify specific fields inside a document without overwriting the entire document.
`$set` adds or updates a field's value, `$unset` removes a field, and `$inc` increments or decrements a numeric value atomically.
For arrays, `$push` appends a new item, `$addToSet` appends an item only if it is not already present, and `$pull` removes items matching a condition.

**Key Points:**
- `$set`: Sets or updates field values; `$unset`: Deletes fields from a document.
- `$inc`: Atomically adds a positive or negative number to a numeric field.
- `$push`: Adds an element to an array (allows duplicates).
- `$addToSet`: Adds an element only if it does not already exist; `$pull` removes matching elements.

**Example:**
```js
db.users.updateOne({ _id: 1 }, {
  $set: { city: "Mumbai" },
  $inc: { loginCount: 1 },
  $addToSet: { roles: "editor" },
  $pull: { tags: "old" }
});
```

**Hindi Summary:**
Update operators poora document replace kiye bina sirf zaroori fields update karte hain: `$set` value set karta hai, `$unset` hatata hai, aur `$inc` number badhata/ghatata hai.
Arrays ke liye `$push` item add karta hai, `$addToSet` bina duplicate ke add karta hai, aur `$pull` matching item remove karta hai.
