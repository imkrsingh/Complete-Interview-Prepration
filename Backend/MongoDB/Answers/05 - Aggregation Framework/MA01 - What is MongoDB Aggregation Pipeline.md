# MA1. What is MongoDB Aggregation Pipeline

**Interview Answer (Simple):**
The MongoDB Aggregation Pipeline is a framework for processing and transforming data in stages. Documents pass through a sequence of stages, where each stage filters, groups, or reshapes the data and sends the result to the next stage. Think of it like a factory assembly line for database queries. It is much more powerful than a regular `find()` query because it can compute totals, averages, and join collections directly on the database server.

**Key Points:**
- Data flows through an array of stages (`$match`, `$group`, `$sort`, etc.) in order.
- Each stage takes documents as input and outputs transformed documents.
- Runs inside the MongoDB server, reducing network traffic to Node.js.
- Used for analytics, reports, dashboards, and complex data transformations.

**Example:**
```js
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } }
]);
```

**Hindi Summary:**
Aggregation Pipeline ek multi-step data processing line hai jahan documents ek stage se dusre stage mein jaate hain.
Har stage data ko filter, group ya transform karta hai aur next stage ko bhejta hai.
Yeh reporting, analytics aur complex calculations directly MongoDB server par karne ke liye use hota hai.
