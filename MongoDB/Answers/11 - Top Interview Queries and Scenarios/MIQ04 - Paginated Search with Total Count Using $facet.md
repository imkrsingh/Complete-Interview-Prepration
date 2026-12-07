# MIQ4. Paginated Search with Total Count Using $facet

**Interview Answer (Simple):**
When building a search API, the frontend usually needs both the current page of results and the total matching count. Instead of running two separate queries, we can use `$facet` in one aggregation pipeline after `$match`. `$facet` runs multiple sub-pipelines in parallel on the matched documents: one branch counts the total, and the other sorts, skips, and limits for the page.

**Key Points:**
- Always put `$match` (and `$search` if any) *before* `$facet` so both branches use indexes and process fewer docs.
- Branch 1 (`metadata`): `[{ $count: "total" }]` returns the total matching count.
- Branch 2 (`data`): `[{ $sort: ... }, { $skip: ... }, { $limit: ... }]` returns the page items.
- For huge collections (millions of docs), separate `find` + `estimatedDocumentCount` or cursor pagination is faster than `$facet`.

**Example:**
```js
const [{ data, meta }] = await Product.aggregate([
  { $match: { category: "books", inStock: true } },
  { $facet: {
    meta: [{ $count: "total" }],
    data: [{ $sort: { createdAt: -1 } }, { $skip: (page - 1) * limit }, { $limit: limit }]
  } }
]);
```

**Hindi Summary:**
Ek hi query me paginated data aur total count dono nikalne ke liye `$match` ke baad `$facet` use karte hain.
Ek branch me `$count` aur dusri me `$sort`, `$skip`, `$limit` chala kar dono results ek saath mil jaate hain.
