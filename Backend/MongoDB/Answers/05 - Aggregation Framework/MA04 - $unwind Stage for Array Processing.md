# MA4. $unwind Stage for Array Processing

**Interview Answer (Simple):**
The `$unwind` stage takes a document containing an array and creates a separate output document for each element in that array. This makes it easy to filter, group, or count individual array items using normal pipeline stages. By default, if the array is empty or missing, `$unwind` drops that document. You can set `preserveNullAndEmptyArrays: true` to keep those documents.

**Key Points:**
- Flattens an array field so each element becomes its own document.
- Commonly placed before `$group` or `$match` on array items.
- Drops documents with empty or missing arrays unless `preserveNullAndEmptyArrays: true` is set.
- Increases document count in the pipeline, so filter early with `$match` first.

**Example:**
```js
db.orders.aggregate([
  { $unwind: { path: "$items", preserveNullAndEmptyArrays: true } },
  { $group: { _id: "$items.product", qtySold: { $sum: "$items.qty" } } }
]);
```

**Hindi Summary:**
`$unwind` kisi array field ke har element ke liye ek alag document bana deta hai.
Isse array ke andar ke items par `$match` ya `$group` lagana aasan ho jata hai.
Empty array wale documents ko bachane ke liye `preserveNullAndEmptyArrays: true` use karte hain.
