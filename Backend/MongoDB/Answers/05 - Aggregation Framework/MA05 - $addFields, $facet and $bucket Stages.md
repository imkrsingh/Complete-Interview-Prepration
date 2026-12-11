# MA5. $addFields, $facet and $bucket Stages

**Interview Answer (Simple):**
`$addFields` adds new computed fields or updates existing ones while keeping all other fields intact. `$facet` runs multiple independent pipelines in parallel on the same input, which is great for getting paginated data and total count in one query. `$bucket` groups documents into custom value ranges, like price brackets or age groups. Together, they power rich dashboards and search pages.

**Key Points:**
- `$addFields`: Adds or overwrites fields without needing to list every existing field like `$project`.
- `$facet`: Runs multiple sub-pipelines at once (e.g., `data` + `totalCount`).
- `$bucket`: Groups documents into defined range boundaries (`0–100`, `100–500`).
- `$facet` sub-pipelines cannot use indexes after the `$facet` stage, so `$match` before it.

**Example:**
```js
db.products.aggregate([
  { $addFields: { finalPrice: { $subtract: ["$price", "$discount"] } } },
  { $facet: {
    items: [{ $limit: 10 }],
    stats: [{ $bucket: { groupBy: "$price", boundaries: [0, 50, 200], default: "200+" } }]
  }}
]);
```

**Hindi Summary:**
`$addFields` purane fields rakhte hue naye calculated fields add karta hai.
`$facet` ek hi query mein multiple pipelines chalata hai, jaise ek sath data aur total count nikalna.
`$bucket` values ko ranges (jaise price bands) mein group karne ke liye use hota hai.
