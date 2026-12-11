# JS06. What is Closure, Lexical Scope and Scope?

**Interview Answer (Simple):**
- **Lexical Scope:** Lexical Scope means a function can access variables from its parent scope because of where it is defined in the code.
- **Closure:** A closure is a function that remembers and accesses variables from its outer scope, even after the outer function has finished execution.
- **Why we use Closures:** Used for **data privacy**, **state management**, and **modular code**.

**Key Points:**
- **Scope:** Defines where a variable or function can be accessed in the code.
- **Types of Scope in JS:**
  1. **Global Scope:** Variables accessible everywhere (ex: `let a = 10, var b = 2, const c = 3`).
  2. **Function Scope:** Variables accessible only inside the function.
  3. **Block Scope (`let`, `const`):** Accessible only inside `{ }`.
- Used heavily in React Hooks (`useState`), Debouncing/Throttling, Currying, and Memoization.

**Example:**
```js
function createCounter() {
  let count = 0; // private via closure
  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

**Hindi Summary:**
**Lexical Scope** matlab function code mein jahan likha hai wahan ke parent scope ke variables access kar sakta hai. **Closure** matlab inner function outer function ke khatam hone ke baad bhi uske variables yaad rakhta hai (data privacy aur state management ke liye use hota hai).
