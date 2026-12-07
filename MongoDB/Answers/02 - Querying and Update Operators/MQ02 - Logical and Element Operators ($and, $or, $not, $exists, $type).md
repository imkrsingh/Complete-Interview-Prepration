# MQ2. Logical and Element Operators ($and, $or, $not, $exists, $type)

**Interview Answer (Simple):**
Logical operators combine multiple query conditions: `$and` requires all conditions to be true, `$or` requires at least one to be true, and `$not` negates a condition.
Note that passing multiple fields in a single filter object already acts as an implicit `$and`.
Element operators check the structure of documents: `$exists` checks whether a field is present, and `$type` checks the BSON data type of a field.

**Key Points:**
- `$and` and `$or` take an array of condition objects; `$nor` requires none to match.
- `$not` inverts a single operator expression (e.g., `{ price: { $not: { $gt: 100 } } }`).
- `$exists: true/false` finds documents where a field exists or is missing.
- `$type` filters by BSON type name or number, like `"string"` or `"int"`.

**Example:**
```js
db.users.find({
  $or: [{ role: "admin" }, { age: { $gte: 18 } }],
  phone: { $exists: true, $type: "string" }
});
```

**Hindi Summary:**
Logical operators (`$and`, `$or`, `$not`) multiple conditions ko combine ya invert karne ke kaam aate hain.
Element operators (`$exists`, `$type`) check karte hain ki document mein koi field maujood hai ya nahi aur uska BSON data type kya hai.
