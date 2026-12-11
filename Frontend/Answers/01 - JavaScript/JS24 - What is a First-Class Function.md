# JS24. What is a First-Class Function?

**Interview Answer (Simple):**
JavaScript functions are first-class citizens. This means that you can:
- Store functions in variables
- Pass them to other functions as arguments
- Return them from other functions as values

**Key Points:**
- Functions are treated just like any other value (strings, numbers, or objects) in JavaScript.
- Because of first-class functions, JavaScript supports **Callbacks**, **Closures**, **Higher-Order Functions (HOF)**, and **Currying**.

**Example:**
```js
// 1. Store in a variable
const sayHi = () => "Hi!";

// 2. Pass as argument & 3. Return from another function
function multiplier(factor) {
  return (num) => num * factor;
}
const double = multiplier(2);
console.log(double(5)); // 10
```

**Hindi Summary:**
JavaScript mein functions first-class citizens hote hain—yani aap unhe variables mein store kar sakte hain, doosre functions mein argument ki tarah pass kar sakte hain, aur return bhi kar sakte hain.
