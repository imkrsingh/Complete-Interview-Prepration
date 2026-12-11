# JP15. Throttle Function Implementation

**Interview Answer (Simple):**
Use a closure storing `lastCall = 0`. On each call, compare `Date.now() - lastCall >= limit`; if enough time has passed, update `lastCall` and invoke `func.apply(this, args)`.

**Code:**
```javascript
function throttle(func, limit) {
  let lastCall = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastCall >= limit) {
      lastCall = now;
      func.apply(this, args);
    }
  };
}
```

**Hindi Summary:**
Closure mein `lastCall` timestamp rakhkar check karte hain ki `now - lastCall >= limit` hua hai ya nahi; agar limit poori ho gayi hai tabhi function execute karte hain.
