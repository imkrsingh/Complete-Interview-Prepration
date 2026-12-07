# LC4. Write a Custom Debounce Function from Scratch

**Interview Answer (Simple):**
Debounce ensures a function only runs after the user stops triggering it for a set delay, like in a search input. Inside my `debounce` wrapper, I keep a `timer` variable in a closure. Every time the returned function is called, I call `clearTimeout(timer)` to cancel the previous timer and start a new `setTimeout` that invokes the original function with `apply(this, args)`.

**Key Points:**
- Uses closure to remember `timer` across multiple calls.
- Clears the old timer on every new call so only the last call executes.
- Preserves `this` context and arguments using `fn.apply(this, args)`.
- Great for search bars, window resize, and auto-save features.

**Example:**
```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
const logSearch = debounce((q) => console.log("Searching:", q), 300);
logSearch("re");
logSearch("react"); // Only logs "Searching: react" after 300ms
```

**Hindi Summary:**
Debounce mein closure ke andar ek `timer` rakhte hain. Jab bhi function dubara call hota hai, purana timer `clearTimeout` se cancel karke naya `setTimeout` set kar dete hain taaki sirf aakhri call chale.
