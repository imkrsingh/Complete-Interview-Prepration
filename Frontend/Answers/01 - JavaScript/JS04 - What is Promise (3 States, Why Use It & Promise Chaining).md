# JS04. What is Promise? (3 States, Why Use It & Promise Chaining)

**Interview Answer (Simple):**
A **Promise** is a JavaScript object representing the eventual completion (or failure) of an asynchronous operation and its resulting value.
It has **3 states**: **`pending`** (initial state), **`fulfilled`** (completed successfully with a value), and **`rejected`** (failed with an error).
We use Promises to avoid **Callback Hell** and write clean, readable async code using **Promise Chaining** (`.then().then().catch()`), where each `.then()` returns a new Promise and `.catch()` handles errors from any step in the chain.

**Key Points:**
- **3 States:**
  1. `pending`: Neither fulfilled nor rejected yet.
  2. `fulfilled`: Operation succeeded (`resolve(value)` -> `.then()`).
  3. `rejected`: Operation failed (`reject(err)` -> `.catch()`).
  *(Once settled, a Promise cannot change state again.)*
- **Why use Promise:** Eliminates deeply nested callbacks (Callback Hell), gives centralized error handling (`.catch()`), and supports parallel execution (`Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`).
- **Promise Chaining:** Returning a value or another Promise inside `.then()` passes it cleanly to the next `.then()`.

**Promise Methods (Why use them? Handle multiple promises together):**
- **`Promise.all()`:** All promises must succeed. If one fails, the whole promise fails.
- **`Promise.race()`:** First finished promise wins, whether it succeeds or fails.
- **`Promise.any()`:** First successful promise wins. Ignores failed promises unless all fail.
- **`Promise.allSettled()`:** Returns result of all promises (success or fail).

**Example:**
```js
fetch("/api/user/1")
  .then((res) => res.json())              // returns a Promise
  .then((user) => fetch(`/api/orders/${user.id}`)) // Promise Chaining
  .then((res) => res.json())
  .then((orders) => console.log(orders))
  .catch((err) => console.error("Failed:", err))
  .finally(() => console.log("Done"));

// Promise Methods Example:
await Promise.all([fetch("/api/a"), fetch("/api/b")]);
await Promise.allSettled([fetch("/api/a"), fetch("/api/fail")]);
await Promise.race([fetch("/api/fast"), fetch("/api/slow")]);
await Promise.any([fetch("/api/mirror1"), fetch("/api/mirror2")]);
```

**Hindi Summary:**
Promise ek object hai jo future mein complete hone wale async kaam ka result represent karta hai. Iske **3 states** hote hain: `pending`, `fulfilled`, aur `rejected`. Callback Hell se bachne ke liye Promise use karte hain, aur **Promise Chaining** (`.then().then().catch()`) se multiple async steps clean tarike se run hote hain.
