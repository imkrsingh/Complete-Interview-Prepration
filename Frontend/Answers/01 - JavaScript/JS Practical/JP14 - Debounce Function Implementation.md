# JP14. Debounce Function Implementation

**Interview Answer (Simple):**
Use a closure storing `timer`. Each call clears any pending timer with `clearTimeout(timer)` and schedules a new `setTimeout` that invokes `func.apply(this, args)` after `delay` ms.

**Code:**
```javascript
function debounce(func, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => {
      func.apply(this, args);
    }, delay);
  };
}
```

**Hindi Summary:**
Closure mein `timer` rakhkar har call par purana timer `clearTimeout` se cancel karte hain aur naya `setTimeout` set karte hain taaki function sirf event rukne ke `delay` ms baad chale.
