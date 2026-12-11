# JS18. What is Debouncing?

**Interview Answer (Simple):**
Debouncing is a technique that ensures a function is executed only after a specified time has passed since the last event.

**Think like this (Real life):**
- **Debouncing = lift button:** You press many times, but the lift moves only after you stop pressing. The function runs only after the event stops.
- **Simple meaning:** `"Wait... wait... ok now run"`

**Use Cases:**
1. Search input
2. Form validation
3. Auto-save

**Key Points:**
- Resets the timer on every new trigger (`clearTimeout` + `setTimeout`).
- Best for **search input autocomplete**, form validation, and window `resize` end events.
- Prevents unnecessary API calls on every keystroke.

**Example:**
```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

**Hindi Summary:**
Debouncing mein function tabhi chalta hai jab user event rukne ke baad specified time beet jaye — jaise lift ka button: jab tak dabate rahoge lift nahi chalegi, rukne ke baad chalegi (`"Wait... wait... ok now run"`).
