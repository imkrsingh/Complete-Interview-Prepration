# JS3. What is the difference between var, let, and const?

**Interview Answer (Simple):**
`var`, `let`, and `const` are used to declare variables in JavaScript, and they differ in scope, hoisting, and reassignment.
`var` is function-scoped and can be redeclared and reassigned, which often causes bugs.
`let` and `const` are block-scoped (inside `{}`), and `const` cannot be reassigned after it is given a value, making `const` the safest default choice.

**Key Points:**
- `var`: function-scoped, can be redeclared and reassigned, hoisted as `undefined`.
- `let`: block-scoped, cannot be redeclared in the same scope, can be reassigned.
- `const`: block-scoped, cannot be redeclared or reassigned (must be initialized).
- Note: objects or arrays declared with `const` can still have their properties or items modified.

**Example:**
```js
var a = 1;
var a = 2; // allowed

let b = 10;
b = 20;    // allowed

const c = 30;
// c = 40; // TypeError: Assignment to constant variable
```

**Hindi Summary:**
`var` function-scoped hota hai aur redeclare bhi ho sakta hai, isliye aajkal avoid kiya jaata hai.
`let` aur `const` block-scoped hote hain; `let` ki value badal sakte hain par `const` ko reassign nahi kar sakte.
