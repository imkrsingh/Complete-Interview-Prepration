# MQ3. Array Query Operators ($all, $elemMatch, $size)

**Interview Answer (Simple):**
MongoDB provides special operators to query arrays cleanly without needing complex joins.
`$all` checks that an array contains all the specified elements regardless of their order, while `$size` matches arrays that have an exact number of items.
`$elemMatch` is used for arrays of objects when you need a single array element to satisfy multiple conditions at the same time.

**Key Points:**
- `$all`: Matches arrays containing every listed value (order does not matter).
- `$size`: Matches arrays with an exact length (does not accept ranges like `$gt`).
- `$elemMatch`: Ensures at least one element in the array matches all given criteria together.
- Without `$elemMatch`, conditions on an array of objects can match across different elements.

**Example:**
```js
db.students.find({
  tags: { $all: ["js", "node"] },
  scores: { $elemMatch: { subject: "math", marks: { $gte: 90 } } },
  badges: { $size: 3 }
});
```

**Hindi Summary:**
Array fields ko query karne ke liye `$all` (saari values honi chahiye), `$size` (exact array length), aur `$elemMatch` use hote hain.
Jab array ke andar objects hon aur ek hi object par multiple conditions lagani hon, tab `$elemMatch` lagana zaroori hota hai.
