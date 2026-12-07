# OC1. Event Loop Output Questions

**Interview Answer (Simple):**
JavaScript executes synchronous code first on the call stack, then drains microtasks (`process.nextTick` and `Promise.then`), and finally runs macrotasks (`setTimeout`, `setImmediate`). When predicting output, trace top-to-bottom synchronous logs first, queue microtasks by priority, and queue timers last.

**Key Points:**
- Execution order: Sync code -> `process.nextTick` -> `Promise.then` -> `setTimeout(..., 0)` / `setImmediate`.
- `async/await` pauses only the `async` function; code after `await` runs as a microtask.
- Inside I/O callbacks, `setImmediate` always runs before `setTimeout(..., 0)`.

**Example:**
```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
process.nextTick(() => console.log("4"));
console.log("5");
// Output: 1, 5, 4, 3, 2
```

**Hindi Summary:**
Sabse pehle synchronous code chalta hai, fir microtasks (`process.nextTick` aur `Promise.then`) execute hote hain, aur sabse last mein `setTimeout` jaise macrotasks chalte hain. Output batate waqt hamesha call stack -> microtask -> macrotask order follow karein.
