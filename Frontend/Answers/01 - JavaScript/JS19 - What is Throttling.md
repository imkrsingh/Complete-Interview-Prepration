# JS19. What is Throttling?

**Interview Answer (Simple):**
Throttling is a technique that ensures a function is executed at most once in a specified time interval, even if the event occurs multiple times.

**Think like this (Real life):**
- **Throttling = water tap:** You can open the tap, but water comes only little-little at a fixed time. The function runs again and again, but slowly.
- **Simple meaning:** `"Run... wait... run... wait..."`

**Use Cases:**
1. Infinite scrolling, scroll event
2. Button spam protection

**Key Points:**
- Guarantees steady execution at most once every `limit` ms (unlike Debouncing, which waits for events to stop).
- Best for **scroll events**, **button spam/double-click prevention**, and **drag/mousemove** handlers.

**Example:**
```js
function throttle(fn, limit) {
  let waiting = false;
  return (...args) => {
    if (waiting) return;
    fn(...args);
    waiting = true;
    setTimeout(() => (waiting = false), limit);
  };
}
```

**Hindi Summary:**
Throttling mein event chahe jitni baar aaye, function fixed time interval mein sirf ek baar chalta hai — jaise water tap (`"Run... wait... run... wait..."`). Scroll aur button-spam rokne ke liye best hai.
