# JS25. What is Currying in JavaScript?

**Interview Answer (Simple):**
Currying means breaking a function with multiple arguments into a chain of functions, each taking one argument.
Currying uses HOF (Higher-Order Functions) because a function returns another function.

**Key Points:**
- Uses **Closures** and **Higher-Order Functions (HOF)** so inner functions remember outer arguments.
- Great for creating reusable, specialized functions (e.g., `logger("ERROR")(msg)` or `multiply(2)(5)`).
- Helps in partial application and cleaner functional composition.

**Example:**
```js
// Normal: add(1, 2, 3)
// Curried:
const add = (a) => (b) => (c) => a + b + c;

console.log(add(1)(2)(3)); // 6

const addTen = add(10);
console.log(addTen(5)(2)); // 17
```

**Hindi Summary:**
Currying ka matlab multiple arguments wale function ko single-argument functions ki chain mein todna (`f(a)(b)(c)`). Ismein Higher-Order Functions (HOF) aur Closures use hote hain kyunki ek function doosra function return karta hai.
