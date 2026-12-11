# JS08. What is the difference between var, let and const?

**Interview Answer (Simple):**
- **`var`:** Function-scoped, allows re-declaration and re-assignment.
- **`let`:** Block-scoped, allows re-assignment but not re-declaration.
- **`const`:** Block-scoped, does not allow re-assignment or re-declaration.

**Key Points:**
- **Hoisting & TDZ:** `var` is hoisted and initialized as `undefined`; `let` and `const` are hoisted into the **Temporal Dead Zone (TDZ)** until their declaration line.
- **`const` with Objects/Arrays:** You cannot reassign a `const` variable (`obj = {}`), but you *can* mutate its inner properties (`obj.name = "A"`).
- **Best Practice:** Always use `const` by default, `let` only when reassignment is needed, and avoid `var`.

**Example:**
```js
var a = 1; var a = 2;    // Allowed (function-scoped)
let b = 1; b = 2;        // Allowed (re-assignment only, block-scoped)
const c = 1;             // Neither re-declaration nor re-assignment
```

**Hindi Summary:**
`var` function-scoped hai aur re-declare + re-assign dono allow karta hai. `let` block-scoped hai aur sirf re-assign allow karta hai. `const` block-scoped hai aur na re-declare na re-assign allow karta hai.
