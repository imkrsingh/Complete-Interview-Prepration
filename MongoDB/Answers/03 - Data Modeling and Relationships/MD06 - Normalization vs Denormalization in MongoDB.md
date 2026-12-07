# MD6. Normalization vs Denormalization in MongoDB

**Interview Answer (Simple):**
Normalization means splitting data into separate collections to avoid duplication, which makes updates easy and keeps data consistent. Denormalization means storing related or repeated data together in one document so reads are super fast without joins. In MongoDB, we usually lean toward denormalization for read-heavy apps, and use normalization when data changes often or is shared everywhere.

**Key Points:**
- **Normalization (Referencing):** Less duplication, easy single-place updates, slower reads (`$lookup`).
- **Denormalization (Embedding/Duplicating):** Fast single-query reads, harder updates across copies.
- Most real apps use a **hybrid** approach based on read vs write ratio.
- Only duplicate fields that rarely change (like `countryName` or `productTitle` in an order).

**Example:**
```js
// Normalized: order stores only userId -> needs lookup for name
{ orderId: 1, userId: "u1" }

// Denormalized: order copies userName -> instant read, no join
{ orderId: 1, userId: "u1", userName: "Karan" }
```

**Hindi Summary:**
Normalization mein data ko alag collections mein rakhte hain taaki duplication na ho aur update aasan rahe.
Denormalization mein data ko ek saath embed ya copy kar dete hain taaki read ek hi query mein fast ho jaaye — MongoDB mein read speed ke liye yeh kaafi common hai.
