# JS02. What is the difference between synchronous and asynchronous JavaScript?

**Interview Answer (Simple):**
- **Synchronous:** Synchronous code runs step by step. Each task waits for the previous task to finish before starting (e.g., normal function calls, loops, calculations).
- **Asynchronous:** Asynchronous code allows tasks to run in the background so the program can continue without waiting (e.g., `setTimeout`, `setInterval`, API calls, Promises, `async/await`).

**Key Points:**
- JavaScript is single-threaded, so long synchronous tasks block the UI/main thread.
- Asynchronous APIs offload waiting work to the browser/Node runtime and resume via the Event Loop.

**Example:**
```js
console.log("Step 1 (Sync)");
setTimeout(() => console.log("Step 2 (Async)"), 0);
console.log("Step 3 (Sync)");
// Output: Step 1 -> Step 3 -> Step 2
```

**Hindi Summary:**
Synchronous code step-by-step chalta hai (har task pichhle ke khatam hone ka wait karta hai). Asynchronous code background mein tasks chalane deta hai taaki program bina ruke aage badh sake (`setTimeout`, Promises, `async/await`).
