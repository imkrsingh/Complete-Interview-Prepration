# JS31. What is Template Literal in JavaScript?

**Interview Answer (Simple):**
A **template literal** is a way to create strings using backticks (`` ` ``) that allows variables and expressions to be embedded easily.

**Key Points:**
- Uses `${expression}` interpolation instead of messy `+` string concatenation.
- Supports **multi-line strings** natively without `\n`.
- Introduced in ES6 (ES2015).

**Example:**
```js
const user = "Aman";
const msg = `Hello ${user},
2 + 2 = ${2 + 2}`;
console.log(msg);
```

**Hindi Summary:**
Template literal backticks (`` ` ``) use karke strings banane ka ES6 tarika hai jismein `${variable}` se variables/expressions aur multi-line strings easily likh sakte hain.
