# JS1. What is Closure in JavaScript?

**Interview Answer (Simple):**
A closure is created when an inner function remembers and can access variables from its outer function, even after the outer function has finished running.
Normally, local variables disappear when a function finishes, but closures keep those variables alive because the inner function still needs them.
We use closures to keep data private, build factory functions, and maintain state across function calls.

**Key Points:**
- Formed automatically whenever a function is defined inside another function.
- Gives the inner function access to its own scope, the outer function's scope, and global scope.
- Helps create private variables that cannot be changed directly from outside.
- Commonly used in callbacks, event handlers, currying, and module patterns.

**Example:**
```js
function createCounter() {
  let count = 0;
  return function () {
    count++;
    return count;
  };
}
const counter = createCounter();
console.log(counter(), counter()); // 1 2
```

**Hindi Summary:**
Closure tab banta hai jab ek inner function apne outer function ke variables ko yaad rakhta hai, chahe outer function execute hokar khatam bhi ho chuka ho.
Iska use private variables banane aur state maintain karne ke liye hota hai.
