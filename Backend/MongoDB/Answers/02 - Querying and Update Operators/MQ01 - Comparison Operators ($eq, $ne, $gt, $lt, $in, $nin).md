# MQ1. Comparison Operators ($eq, $ne, $gt, $lt, $in, $nin)

**Interview Answer (Simple):**
Comparison operators in MongoDB let us filter documents by comparing a field's value against a target value, just like `=`, `!=`, `>`, and `<` in SQL.
We use `$eq` for equal, `$ne` for not equal, `$gt` / `$gte` for greater than (or equal), and `$lt` / `$lte` for less than (or equal).
When we want to match against a list of possible values, we use `$in`, and to exclude a list of values, we use `$nin`.

**Key Points:**
- `$eq` / `$ne`: Matches values equal to or not equal to a specified value.
- `$gt`, `$gte`, `$lt`, `$lte`: Range comparisons for numbers, dates, or strings.
- `$in`: Matches any value present in a given array (like SQL `IN`).
- `$nin`: Matches values not in the array (also matches if the field is missing).

**Example:**
```js
db.products.find({
  price: { $gte: 500, $lt: 2000 },
  category: { $in: ["books", "electronics"] },
  status: { $ne: "discontinued" }
});
```

**Hindi Summary:**
Comparison operators se hum field ki value ko compare karke documents filter karte hain, jaise `$gt`, `$lt`, `$eq`, aur `$ne`.
Agar multiple values mein se kisi ek se match karna ho toh `$in`, aur unhe exclude karna ho toh `$nin` use karte hain.
