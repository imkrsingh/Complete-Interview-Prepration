# MF2. Difference between MongoDB and SQL (PostgreSQL-MySQL)

**Interview Answer (Simple):**
MongoDB is a NoSQL document database that stores data as JSON-like documents, while SQL databases like PostgreSQL and MySQL store data in tables with rows and columns.
MongoDB has a flexible schema, whereas SQL requires a predefined schema before you insert data.
SQL is great for complex joins and strict multi-table transactions, while MongoDB shines with hierarchical data, fast iteration, and horizontal scaling.

**Key Points:**
- Storage: MongoDB uses collections and documents; SQL uses tables and rows.
- Schema: MongoDB is schema-flexible; SQL enforces a strict fixed schema.
- Relations: SQL uses JOINs and foreign keys; MongoDB prefers embedding or `$lookup`.
- Scaling: MongoDB scales horizontally easily (sharding); SQL traditionally scales vertically.

**Example:**
```js
// MongoDB stores nested data directly in one document
db.orders.insertOne({
  orderId: 101,
  customer: { name: "Amit", city: "Delhi" },
  items: ["Laptop", "Mouse"]
});
```

**Hindi Summary:**
SQL databases mein data fixed tables aur rows mein hota hai aur joins use hote hain, jabki MongoDB mein data flexible JSON-like documents mein rehta hai.
Complex relationships ke liye SQL better hai, aur fast development ya flexible data ke liye MongoDB use hota hai.
