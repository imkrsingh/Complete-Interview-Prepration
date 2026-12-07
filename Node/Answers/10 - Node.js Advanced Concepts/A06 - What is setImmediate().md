# A6. What is setImmediate()?

**Interview Answer (Simple):**
`setImmediate()` schedules a callback to run in the Check phase of the Event Loop, which happens right after the current I/O (Poll) phase finishes.
Even though the name says "immediate", it does not interrupt current synchronous code or run before `process.nextTick` and Promises.
It is especially handy when you want a function to run right after current file or network callbacks finish, or when you want to split heavy synchronous work into smaller chunks.
By yielding back to `setImmediate()` between chunks, incoming requests don't get blocked.

**Key Points:**
- Runs in the **Check** phase, right after the **Poll** (I/O) phase.
- Always runs after synchronous code, `process.nextTick()`, and Promises.
- Inside an I/O callback (like `fs.readFile`), `setImmediate()` always runs before `setTimeout(fn, 0)`.
- Can be cancelled before it runs using `clearImmediate(id)`.

**Example:**
```js
const fs = require('fs');
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
// Output: immediate -> timeout
```

**Hindi Summary:**
`setImmediate()` naam se immediate lagta hai, par ye Event Loop ke Check phase mein chalta hai — yaani I/O (Poll) phase ke turant baad.
I/O callback ke andar ye hamesha `setTimeout(fn, 0)` se pehle chalta hai.
Heavy sync kaam ko chhote chunks mein todne ke liye bhi ye best hai taaki baaki requests block na hon.
