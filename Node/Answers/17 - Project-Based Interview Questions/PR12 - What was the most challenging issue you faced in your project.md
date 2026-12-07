# PR12. What was the most challenging issue you faced in your project?

**Interview Answer (Simple):**
In our e-commerce project, our toughest bug was inventory overselling during a flash sale when multiple users ordered the last item at the same time.
Our old code read the product stock first and saved the order in a separate step, so two concurrent requests both passed the check and drove stock negative.
I fixed it by replacing that logic with an atomic `findOneAndUpdate` check inside a MongoDB transaction, plus an idempotency key for duplicate clicks.
We verified the fix by firing 20 parallel requests for an item with 3 units left, and exactly 3 succeeded cleanly.

**Key Points:**
- **Situation:** High traffic caused negative stock and duplicate orders on double clicks.
- **Root Cause:** A check-then-act race condition between reading stock and saving the order.
- **Fix:** Used atomic `stock: { $gte: qty }` updates inside a MongoDB transaction + idempotency key.
- **Result:** Completely stopped overselling and duplicate order tickets in production.

**Example:**
```js
const updated = await Product.findOneAndUpdate(
  { _id: item.productId, stock: { $gte: item.qty } },
  { $inc: { stock: -item.qty } },
  { new: true, session }
);
```

**Hindi Summary:**
Mere project ka sabse bada challenge flash sale ke time concurrent checkout ki wajah se stock negative ho jana aur duplicate orders banna tha.
Purana code pehle stock read karta tha aur baad mein minus karta tha, jisse race condition ho rahi thi.
Isko maine MongoDB transaction mein atomic `findOneAndUpdate` aur idempotency key lagakar fix kiya aur 20 parallel requests se test kiya.
