# MIQ3. Update Nested Array Element Safely ($ positional operator)

**Interview Answer (Simple):**
To update a specific element inside an array, we match the document and the array element in the filter, then use the `$` positional operator in `$set`. The `$` acts as a placeholder for the first array element that matched the filter condition. If we need to update multiple matching elements or deeply nested arrays, we use `$[]` or `arrayFilters` (`$[elem]`).

**Key Points:**
- Put the array item condition (like `"items.productId": prodId`) in the query filter.
- Use `"items.$.qty": 5` to update only that matched element safely.
- Use `$[elem]` with `arrayFilters` when updating nested arrays or multiple matched items.
- Always check `modifiedCount` to verify the item actually existed and changed.

**Example:**
```js
await db.carts.updateOne(
  { userId, "items.productId": productId },
  { $set: { "items.$.qty": newQty } }
);
// For nested arrays or multiple matches:
// { $set: { "items.$[el].qty": 0 } }, { arrayFilters: [{ "el.qty": { $lt: 0 } }] }
```

**Hindi Summary:**
Array ke andar kisi ek element ko update karne ke liye filter me uski condition daalte hain aur `$set` me `$` positional operator use karte hain.
Agar multiple ya nested array items update karne ho toh `arrayFilters` (`$[el]`) use karte hain.
