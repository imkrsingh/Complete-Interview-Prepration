# JS35. What is IIFE (Immediately Invoked Function Expression)?

**Interview Answer (Simple):**
**IIFE** (Immediately Invoked Function Expression) is a function that runs immediately after it is defined.

**Use Case:**
- To avoid polluting the global scope
- To create a private scope

**Key Points:**
- Wrapped in parentheses `(function () { ... })()` so JS treats it as a function expression and invokes it right away.
- Also works with arrow functions: `(() => { ... })()`.
- Useful for one-time initialization and async top-level wrappers (`(async () => { ... })()`).

**Example:**
```js
(function () {
  const secret = "private";
  console.log("IIFE ran:", secret);
})();
// console.log(secret); // ReferenceError (private scope!)
```

**Hindi Summary:**
IIFE ek aisa function hai jo define hote hi turant execute ho jaata hai—global scope ko pollute hone se bachane aur private scope banane ke liye use hota hai.
