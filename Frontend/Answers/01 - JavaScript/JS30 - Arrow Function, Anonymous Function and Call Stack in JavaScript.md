# JS30. Arrow Function, Anonymous Function and Call Stack in JavaScript

**Interview Answer (Simple):**
- **Arrow Function:** An Arrow function is a shorter syntax for writing functions in JS that **does not have its own `this`**.
  - **Why use:** Cleaner and more readable than regular functions.
  - **Use case:** Callbacks (with `map`, `filter`, `reduce`) and `setTimeout`.
- **Anonymous Function:** A function without a name.
  - **Why use:** Used for one-time functions without a name (callbacks, event handlers, one-time execution).
- **Call Stack:** The **call stack** is where JS stores and executes function calls one by one. It follows **LIFO** (Last In, First Out).

**Key Points:**
- Arrow functions inherit `this` from their surrounding lexical scope.
- If recursion has no base case, the Call Stack overflows (`Maximum call stack size exceeded`).

**Example:**
```js
// Arrow + Anonymous function as callback
[1, 2, 3].map((n) => n * 2);

// Call Stack (LIFO)
function a() { b(); }
function b() { console.log("Top of stack"); }
a(); // Stack: a -> b -> pop b -> pop a
```

**Hindi Summary:**
**Arrow Function** short syntax hai jiska apna `this` nahi hota (`map`/`filter`/`setTimeout` mein best). **Anonymous Function** bina naam ka one-time function hota hai. **Call Stack** LIFO order mein function calls execute karta hai.
