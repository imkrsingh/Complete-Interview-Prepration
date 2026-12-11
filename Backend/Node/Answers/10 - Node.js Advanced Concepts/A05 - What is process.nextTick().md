# A5. What is process.nextTick()?

**Interview Answer (Simple):**
`process.nextTick()` lets you schedule a callback to run immediately after the current function finishes, before the Event Loop moves on to any timers, I/O, or even Promises.
It is the highest-priority async queue in Node.js, sitting right between synchronous code and the rest of the Event Loop.
Developers mostly use it when they want an event or callback to fire asynchronously right after setup—so the caller still has time to attach listeners.
However, you should avoid calling `process.nextTick()` in a loop, because Node will keep emptying it and starve I/O forever.

**Key Points:**
- Runs right after the current call stack clears, even before Promise `.then()` callbacks.
- Useful for keeping an API consistently async (for example, returning cached data asynchronously).
- Lets a constructor finish before emitting an event like `'ready'`.
- Recursive `nextTick` calls freeze the Event Loop; prefer `setImmediate()` for breaking up big tasks.

**Example:**
```js
console.log('1');
process.nextTick(() => console.log('2 - nextTick'));
Promise.resolve().then(() => console.log('3 - promise'));
console.log('4');
// Output: 1 -> 4 -> 2 - nextTick -> 3 - promise
```

**Hindi Summary:**
`process.nextTick()` callback ko current code ke turant baad chalata hai — Event Loop aage badhne aur Promises chalne se bhi pehle.
Ye event listeners attach hone ke baad event emit karne ya API ko consistent async rakhne ke kaam aata hai.
Isko loop mein recursively mat chalao warna server hang (starve) ho jayega.
