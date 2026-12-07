# A14. What is callback hell and how do you avoid it?

**Interview Answer (Simple):**
Callback hell happens when you put async callbacks inside other callbacks several levels deep, creating hard-to-read nested code often called the "pyramid of doom".
Because each step depends on the previous one, you end up repeating error checks at every level, which makes bugs hard to spot and code hard to maintain.
The cleanest way to avoid it today is using `async/await` or Promises, which turn nested steps into flat top-to-bottom code with one `try/catch` or `.catch()`.
You can also break big handlers into small named functions and run independent tasks together with `Promise.all()`.

**Key Points:**
- Deep nesting makes code unreadable, repeats `if (err)` checks, and hurts debugging.
- **Best fix:** switch callbacks to Promises and `async/await` (use `util.promisify` for old APIs).
- Split steps into small named functions instead of inline anonymous callbacks.
- Run independent async steps in parallel using `Promise.all()`.

**Example:**
```js
// Flat async/await instead of deeply nested callbacks
try {
  const user = await login(email, pass);
  const orders = await getOrders(user.id);
} catch (err) { handleError(err); }
```

**Hindi Summary:**
Callback hell tab banta hai jab ek callback ke andar doosra aur uske andar teesra callback likhte hain — code padhna aur debug karna mushkil ho jata hai.
Isse bachne ke liye `async/await` ya Promises use karo, jisse code seedha aur clean rehta hai aur error ek `try/catch` mein handle hota hai.
Chhote named functions aur `Promise.all()` bhi code ko flat rakhte hain.
