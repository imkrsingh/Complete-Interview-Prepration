# A7. What is the difference between setTimeout() and setImmediate()?

**Interview Answer (Simple):**
Both schedule a callback to run later, but they belong to different phases of the Event Loop.
`setTimeout(fn, 0)` runs in the **Timers** phase after at least 1 millisecond, while `setImmediate(fn)` runs in the **Check** phase right after I/O callbacks finish.
If you call both at the top level of a script, either one can run first depending on how fast the process starts.
However, inside an I/O callback like reading a file or handling a request, `setImmediate()` is guaranteed to run first because Check comes right after Poll.

**Key Points:**
- `setTimeout(fn, 0)` runs in the **Timers** phase (clamped to >= 1ms); cancel with `clearTimeout()`.
- `setImmediate(fn)` runs in the **Check** phase right after I/O; cancel with `clearImmediate()`.
- At top level, execution order is non-deterministic (depends on startup timing).
- Inside an I/O callback, `setImmediate()` always runs before `setTimeout(fn, 0)`.

**Example:**
```js
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
// Guaranteed output: immediate -> timeout
```

**Hindi Summary:**
`setTimeout(fn, 0)` Timers phase mein chalta hai (minimum ~1ms wait), aur `setImmediate()` Check phase mein I/O ke turant baad chalta hai.
Top-level code mein dono ka order fix nahi hota, startup speed par depend karta hai.
Lekin kisi I/O callback ke andar `setImmediate()` hamesha `setTimeout(fn, 0)` se pehle chalta hai.
