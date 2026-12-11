# A4. What is the difference between Microtask Queue and Callback Queue?

**Interview Answer (Simple):**
Both queues hold async callbacks waiting to run after your current synchronous code finishes, but the Microtask Queue has higher priority.
The Microtask Queue holds `process.nextTick()` and Promise callbacks (`.then`, `.catch`, `await`), and Node empties all of them completely before moving to the next step.
The Callback Queue (also called the macrotask queue) holds `setTimeout`, `setInterval`, `setImmediate`, and I/O callbacks, which wait for their Event Loop phase.
That's why a resolved Promise always runs before `setTimeout(..., 0)`.

**Key Points:**
- Priority order: Sync code -> `process.nextTick` -> Promises -> Timers/I/O/`setImmediate`.
- Microtasks drain completely after the call stack clears and between every Event Loop phase.
- Inside microtasks, `process.nextTick()` always runs before Promise callbacks.
- Infinite recursive microtasks will starve the Event Loop and block I/O.

**Example:**
```js
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('sync');
// Output: sync -> nextTick -> promise -> timeout
```

**Hindi Summary:**
Microtask Queue (`process.nextTick` aur Promises) ki priority zyada hoti hai aur ye har phase ke baad poori khaali hoti hai.
Callback Queue (`setTimeout`, `setImmediate`, I/O) mein callbacks Event Loop ke phases mein baari-baari chalte hain.
Isiliye Promise ka callback hamesha `setTimeout(fn, 0)` se pehle chalta hai.
