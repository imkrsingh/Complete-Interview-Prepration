# MA7. $graphLookup for Hierarchical Data

**Interview Answer (Simple):**
`$graphLookup` is an aggregation stage used to traverse recursive or tree-like relationships within a collection. For example, you can find all managers above an employee, all subcategories under a category, or replies in a nested comment thread. It keeps following references step by step until no more matches are found or a max depth is reached. This avoids writing recursive loops in Node.js.

**Key Points:**
- Performs recursive lookups on hierarchical or graph-structured data.
- `startWith` sets the initial value, and `connectFromField` links to `connectToField`.
- Supports `maxDepth` to limit recursion levels and `depthField` to track level numbers.
- Best when the referenced field (`connectToField`) is indexed.

**Example:**
```js
db.employees.aggregate([
  { $match: { name: "Alice" } },
  { $graphLookup: {
    from: "employees", startWith: "$managerId",
    connectFromField: "managerId", connectToField: "_id",
    as: "reportingChain", maxDepth: 5
  }}
]);
```

**Hindi Summary:**
`$graphLookup` tree ya hierarchy wale data ko recursively search karne ke liye use hota hai.
Jaise ek employee ke saare managers ya ek category ki saari subcategories ek hi query mein nikalna.
Isme `maxDepth` aur `depthField` se recursion depth control aur track kar sakte hain.
