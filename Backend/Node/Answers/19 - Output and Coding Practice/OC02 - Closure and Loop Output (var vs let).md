# OC2. Closure and Loop Output (var vs let)

**Interview Answer (Simple):**
`var` is function-scoped, so a `for` loop with `var` shares a single variable across all iterations, causing `setTimeout` callbacks to print the final value. `let` is block-scoped, creating a fresh binding per iteration so each callback remembers its own value.

**Key Points:**
- With `var`, all callbacks close over the same `i` reference (prints `3, 3, 3`).
- With `let`, each iteration gets a new lexical binding (prints `0, 1, 2`).
- Classic `var` fix without `let`: wrap `setTimeout` in an IIFE `(i => ...)(i)` or pass `i` as the 3rd arg to `setTimeout`.

**Example:**
```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 0);
}
// Output: var: 3, var: 3, var: 3

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let:", j), 0);
}
// Output: let: 0, let: 1, let: 2
```

**Hindi Summary:**
`var` function-scoped hota hai, isliye loop ke saare `setTimeout` callbacks ek hi `i` ko share karte hain aur final value `3` print hoti hai. `let` block-scoped hota hai, isliye har iteration mein naya variable banta hai aur `0, 1, 2` print hota hai.
