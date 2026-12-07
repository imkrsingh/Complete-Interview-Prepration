# A10. What is Promise.all()?

**Interview Answer (Simple):**
`Promise.all()` takes an array of Promises, runs them in parallel, and waits until every single one succeeds.
It returns a single Promise with an array of all the results in the exact same order you passed them in—not the order they finished.
It follows a "fail-fast" rule: if even one Promise fails, `Promise.all()` rejects right away with that error.
Use it when your feature needs all pieces of data together, like loading a user's profile and permissions at the same time.

**Key Points:**
- Runs tasks in parallel; total time is roughly the slowest task, not the sum.
- Output array order always matches the input array order.
- Fail-fast: one rejection immediately rejects `Promise.all()`, though other tasks still finish in background.
- Avoid firing hundreds of DB queries at once with it; batch large lists instead.

**Example:**
```js
const [user, orders] = await Promise.all([
  getUser(id),    // 100ms
  getOrders(id),  // 150ms
]);
// Finishes in ~150ms if both succeed; fails fast if either rejects
```

**Hindi Summary:**
`Promise.all()` saare Promises ko ek saath parallel chalata hai aur tab resolve hota hai jab sab pass ho jayein.
Result same input order mein milta hai, lekin agar ek bhi Promise fail ho gaya to poora `Promise.all()` turant reject ho jata hai.
Tab use karo jab aage badhne ke liye saara data zaroori ho.
