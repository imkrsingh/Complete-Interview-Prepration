# JS03. What is Callback, Callback Function and Callback Hell?

**Interview Answer (Simple):**
A **callback function** is a function that is passed as an argument to another function and is called later after some work is done.
- **Why do we use callback functions?** To handle asynchronous operations.
- **Where are callback functions used?** `setTimeout`, `setInterval`, API calls, and Array Methods (`map`, `filter`, `forEach`).
- **Callback Hell:** Deeply nested callbacks inside callbacks (pyramid of doom) that become hard to read and debug—solved using **Promises** or **`async/await`**.

**Key Points:**
- Works because JavaScript functions are **First-Class Citizens**.
- Can run synchronously (like `arr.map(cb)`) or asynchronously (like `setTimeout(cb, 1000)`).

**Example:**
```js
function fetchData(callback) {
  setTimeout(() => {
    callback("Data loaded");
  }, 1000);
}

fetchData((msg) => console.log(msg));
```

**Hindi Summary:**
Callback function woh function hai jo kisi doosre function mein argument ki tarah pass hota hai aur kaam poora hone ke baad call hota hai (`setTimeout`, API calls, `map`/`filter`/`forEach`). Bahut zyada nested callbacks ko **Callback Hell** kehte hain, jise Promises/`async-await` se solve karte hain.
