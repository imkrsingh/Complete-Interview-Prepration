# JS07. What is Hoisting and Temporal Dead Zone (TDZ)?

**Interview Answer (Simple):**
- **Hoisting:** Hoisting is a JS mechanism where variable and function declarations are moved to the top of their containing scope during the compilation phase, before code execution.
- **TDZ (Temporal Dead Zone):** TDZ is the time where `let` and `const` variables exist, but cannot be used before they are initialized.

**Key Points:**
- **`var`:** Hoisted and initialized with `undefined`.
- **`let` & `const`:** Hoisted into the **TDZ** — accessing them before their line throws `ReferenceError`.
- **Function Declarations:** Fully hoisted (can be called before definition); **Function Expressions / Arrow Functions** follow `var`/`let`/`const` rules.

**Example:**
```js
console.log(a); // undefined (var is hoisted)
var a = 10;

// console.log(b); // ReferenceError: Cannot access 'b' before initialization (TDZ)
let b = 20;
```

**Hindi Summary:**
**Hoisting** mein variable aur function declarations execution se pehle scope ke top par move ho jaate hain. **TDZ** woh time period hai jab `let`/`const` exist toh karte hain par initialization se pehle use karne par `ReferenceError` aata hai.
