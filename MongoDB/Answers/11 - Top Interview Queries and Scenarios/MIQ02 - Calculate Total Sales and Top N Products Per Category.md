# MIQ2. Calculate Total Sales and Top N Products Per Category

**Interview Answer (Simple):**
To get total sales and top N products per category, I use an aggregation pipeline. First, I `$group` by `category` and `productId` to sum each product's sales, then `$sort` by sales descending. Next, I `$group` again by `category` to sum the category total and `$push` products into an array, and finally use `$slice` to keep only the top N items.

**Key Points:**
- Stage 1: `$group` by `{ category: "$category", product: "$product" }` and sum `sales`.
- Stage 2: `$sort` by `totalSales: -1` so the best-selling products come first.
- Stage 3: `$group` by `$_id.category`, sum `categorySales`, and `$push` product objects.
- Stage 4: Use `$slice: ["$products", 3]` in `$project` to get the top 3 per category.

**Example:**
```js
db.orders.aggregate([
  { $group: { _id: { cat: "$category", prod: "$product" }, sales: { $sum: "$amount" } } },
  { $sort: { sales: -1 } },
  { $group: { _id: "$_id.cat", totalSales: { $sum: "$sales" },
              top: { $push: { product: "$_id.prod", sales: "$sales" } } } },
  { $project: { totalSales: 1, top3: { $slice: ["$top", 3] } } }
]);
```

**Hindi Summary:**
Pehle `category + product` par `$group` karke sales sum karte hain aur descending `$sort` karte hain.
Phir `category` par `$group` karke `$push` se list banate hain aur `$slice` se top N products nikalte hain.
