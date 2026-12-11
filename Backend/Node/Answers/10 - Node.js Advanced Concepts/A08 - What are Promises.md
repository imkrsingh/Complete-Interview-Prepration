# A8. What are Promises?

**Interview Answer (Simple):**
A Promise is a JavaScript object that represents the future result of an async task, like fetching data from a database or an API.
It always sits in one of three states: **pending** (still running), **fulfilled** (finished with a value), or **rejected** (failed with an error).
Once a Promise settles into fulfilled or rejected, its result is locked and can never change again.
Promises replaced messy nested callbacks by letting you chain steps cleanly with `.then()` and handle errors in one place with `.catch()`.

**Key Points:**
- Three states: `pending`, `fulfilled` (resolved), and `rejected`.
- `.then()` handles success and returns a new Promise so you can chain calls.
- `.catch()` catches errors from any step above it; `.finally()` runs either way.
- Promise callbacks run in the **Microtask Queue**, right after `process.nextTick()`.

**Example:**
```js
getUser(1)
  .then((user) => getOrders(user.id))
  .then((orders) => console.log(orders))
  .catch((err) => console.error('Failed:', err.message));
```

**Hindi Summary:**
Promise ek object hai jo kisi async kaam ke future result ko dikhata hai — ya to kaam pending hai, ya fulfilled (pass), ya rejected (fail).
Ek baar settle hone ke baad Promise ka state change nahi hota.
Ye callback hell khatam karta hai aur `.then()` se chaining aur `.catch()` se single error handling deta hai.
