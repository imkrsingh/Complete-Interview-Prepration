# LC7. Tricky JavaScript Output (this, Closures, Promises, ==)

**Interview Answer (Simple):**
Most tricky JS output questions test four core rules: event loop priority, closures, `this` binding, and loose equality coercion. Microtasks like `Promise.then` always run before macrotasks like `setTimeout`. Loops with `var` share one function-scoped variable across closures, whereas `let` creates a fresh block-scoped binding per iteration.

**Key Points:**
- Execution order: Synchronous code -> Microtasks (`Promise`) -> Macrotasks (`setTimeout`).
- `var` in a `for` loop with `setTimeout` prints the final value; `let` prints `0, 1, 2`.
- Arrow functions inherit `this` from their outer scope; regular functions depend on how they are called.
- `==` coerces types (`0 == false` is `true`, `null == undefined` is `true`); `===` does not.

**Example:**
```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
// Output: 1, 4, 3, 2

for (var i = 0; i < 3; i++) setTimeout(() => console.log("var:", i), 0); // 3, 3, 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log("let:", j), 0); // 0, 1, 2
console.log([] == ![], null == undefined); // true true
```

**Hindi Summary:**
Event loop mein pehle sync code, phir `Promise` (microtask), aur last mein `setTimeout` (macrotask) chalta hai. `var` loop mein ek hi reference share karta hai jabki `let` har iteration mein naya scope banata hai.
