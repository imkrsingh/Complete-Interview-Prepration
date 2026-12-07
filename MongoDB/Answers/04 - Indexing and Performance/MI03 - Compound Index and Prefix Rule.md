# MI3. Compound Index and Prefix Rule

**Interview Answer (Simple):**
A compound index is a single index built on multiple fields in a specific order, like `{ country: 1, city: 1, age: 1 }`. The Prefix Rule says that MongoDB can reuse this index for any query that filters on the leading fields from left to right. For example, it works for `country`, or `country + city`, or all three, but it cannot use the index if your query only filters on `city` or `age`.

**Key Points:**
- Field order in a compound index matters a lot.
- Index `{ a: 1, b: 1, c: 1 }` supports queries on `a`, `(a, b)`, and `(a, b, c)`.
- It does **not** efficiently support queries on `b` alone or `(b, c)`.
- You can drop redundant single indexes like `{ a: 1 }` if `{ a: 1, b: 1 }` exists.

**Example:**
```js
db.users.createIndex({ country: 1, city: 1, age: 1 });

db.users.find({ country: "IN", city: "Pune" }); // Uses index (prefix)
db.users.find({ city: "Pune" });                // Cannot use index (skips country)
```

**Hindi Summary:**
Compound index ek saath multiple fields par banta hai, aur Prefix Rule ke hisaab se yeh left-to-right kaam karta hai.
Agar index `{ a, b, c }` par hai toh `a` ya `a + b` ki query mein chalega, lekin sirf `b` ya `c` par query karoge toh index use nahi hoga.
