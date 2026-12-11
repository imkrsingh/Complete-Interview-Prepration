# JS01. What is Event Loop? (Microtasks, Macrotasks & Timers)

**Interview Answer (Simple):**
The **event loop** is a mechanism in JS that manages asynchronous code. It keeps checking the call stack, and when the stack is empty, it runs waiting tasks — first promises (**microtasks**) and then timers or events (**macrotasks**).

**What are Microtasks and Macrotasks?**
- Microtasks and Macrotasks are two types of queues used by the JS event loop to handle asynchronous code.
- **Microtasks** (Promises) have higher priority and run first.
- **Macrotasks** (`setTimeout`, events) run after microtasks.

**`setTimeout` vs `setInterval`:**
- **`setTimeout`:** A JS function used to execute a function once after a specified delay.
- **`setInterval`:** A JS function used to execute a function repeatedly at fixed time intervals.

**Example:**
```js
console.log("1");
setTimeout(() => console.log("2 - Macrotask"), 0);
Promise.resolve().then(() => console.log("3 - Microtask"));
console.log("4");
// Output: 1 -> 4 -> 3 -> 2
```

**Hindi Summary:**
Event Loop JS mein async code manage karta hai: Call Stack empty hone par pehle **Microtasks (Promises - high priority)** aur phir **Macrotasks (`setTimeout`, events)** chalata hai. `setTimeout` ek baar delay ke baad chalta hai, aur `setInterval` fixed interval par baar-baar chalta hai.
