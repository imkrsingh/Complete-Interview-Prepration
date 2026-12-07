# MP1. Designing E-commerce Schema in MongoDB

**Interview Answer (Simple):**
In an e-commerce app, I use a hybrid approach: I reference big or independent collections and embed small snapshot data. Users and Products stay in separate collections because products can be huge and change often. Orders live in their own collection, but each order embeds a snapshot of the product name and price at purchase time so past invoices never change if a product price updates later.

**Key Points:**
- Keep `users`, `products`, and `orders` in separate collections to avoid the 16MB document limit.
- Embed `items` inside `orders` with `productId`, `title`, `price`, and `qty` as a historical snapshot.
- Embed small `addresses` inside `users` since a user usually has only 2–5 addresses.
- Index `orders` on `{ userId: 1, createdAt: -1 }` for fast order history pages.

**Example:**
```js
const orderSchema = new mongoose.Schema({
  userId: { type: mongoose.Schema.Types.ObjectId, ref: "User", required: true },
  items: [{
    productId: { type: mongoose.Schema.Types.ObjectId, ref: "Product" },
    title: String, price: Number, qty: Number
  }],
  totalAmount: Number
}, { timestamps: true });
```

**Hindi Summary:**
E-commerce me `users`, `products` aur `orders` alag collections me rakhte hain.
Order ke andar `items` ka price aur title snapshot embed karte hain taaki baad me product price change hone par purana bill na badle.
