# JS05. What is Async/Await and Difference Between Promise and Async/Await?

**Interview Answer (Simple):**
`async/await` is syntactic sugar that allows us to write Promise-based asynchronous code in a simpler and more readable way.
- **`async`:** Makes a function return a Promise.
- **`await`:** Waits for the Promise to finish.

**Why do we use `async/await`?**
- To write asynchronous code in a simple way.
- To avoid `.then()` chaining.

**Key Points (Promise vs Async/Await):**
- **Promises** use `.then()/.catch()` chains; **`async/await`** uses clean `try/catch` blocks.
- `await` only pauses execution inside that `async` function—it does not block the main thread.
- For parallel tasks, combine with `await Promise.all([p1, p2])` instead of awaiting sequentially.

**Example:**
```js
async function getUserOrders() {
  try {
    const userRes = await fetch("/api/user/1");
    const user = await userRes.json();
    return user;
  } catch (err) {
    console.error("Error:", err);
  }
}
```

**Hindi Summary:**
`async/await` Promises ke upar syntactic sugar hai jo async code ko simple aur readable banata hai (`async` function hamesha Promise return karta hai, aur `await` Promise complete hone ka wait karta hai — `.then()` chaining aur `try/catch` clean ho jaate hain).
