# MIQ5. Inventory Deduction Safely Without Overselling

**Interview Answer (Simple):**
If two users buy the last item at the same time, reading the stock in Node.js first and then updating it causes a race condition and overselling. To prevent this, I do an atomic check-and-update in a single MongoDB operation using `findOneAndUpdate`. I put `stock: { $gte: qty }` inside the filter and `$inc: { stock: -qty }` in the update, so MongoDB locks that document and never lets stock go negative.

**Key Points:**
- Never do `findById()` -> check `if (stock >= qty)` -> `save()` in application code.
- Put `stock: { $gte: qty }` in the query filter and `$inc: { stock: -qty }` in the update.
- If `findOneAndUpdate` returns `null`, it means stock was insufficient; return an out-of-stock error.
- For multi-item carts, wrap multiple stock deductions inside a MongoDB multi-document transaction (`session.withTransaction`).

**Example:**
```js
const updated = await Product.findOneAndUpdate(
  { _id: productId, stock: { $gte: qty } },
  { $inc: { stock: -qty } },
  { new: true }
);
if (!updated) throw new Error("Insufficient stock");
```

**Hindi Summary:**
Overselling rokne ke liye Node.js me stock check karke save nahi karte, balki ek atomic `findOneAndUpdate` chalate hain.
Filter me `stock: { $gte: qty }` aur update me `$inc: { stock: -qty }` rakhne se stock kabhi minus me nahi jaata.
