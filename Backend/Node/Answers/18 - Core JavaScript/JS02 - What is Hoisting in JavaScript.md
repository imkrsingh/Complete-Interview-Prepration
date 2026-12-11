# JS2. What is Hoisting in JavaScript?

**Interview Answer (Simple):**
Hoisting is JavaScript's default behavior of moving variable and function declarations to the top of their scope before the code actually runs.
Because of this, you can call a regular function before you write it in your file.
However, `var` variables are hoisted with a value of `undefined`, while `let` and `const` are hoisted too but stay in a Temporal Dead Zone until their line is reached.

**Key Points:**
- Only declarations are hoisted, not initializations (assignments).
- Regular function declarations are fully hoisted and can be called before they appear.
- `var` is hoisted and initialized as `undefined`.
- `let` and `const` throw a `ReferenceError` if accessed before their declaration line.

**Example:**
```js
sayHi(); // "Hi!" (works due to hoisting)
function sayHi() {
  console.log("Hi!");
}

console.log(a); // undefined
var a = 10;
```

**Hindi Summary:**
Hoisting ka matlab hai ki JavaScript code chalne se pehle variable aur function declarations ko scope ke top par le jaati hai.
`var` ki value `undefined` milti hai, jabki `let` aur `const` declare hone se pehle use karne par error dete hain.
