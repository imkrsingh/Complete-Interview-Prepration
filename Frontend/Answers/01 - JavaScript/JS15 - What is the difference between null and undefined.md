# JS15. What is the difference between null and undefined?

**Interview Answer (Simple):**
- **`undefined`:** Means a variable is declared but has not been assigned any value yet.
- **`null`:** Means an intentional absence of value (value is empty on purpose).

**Key Points:**
- `typeof undefined` is `"undefined"`, whereas `typeof null` is `"object"` (famous JS legacy bug).
- `null == undefined` is `true`, but `null === undefined` is `false`.
- Function parameters with no argument passed default to `undefined`.

**Example:**
```js
let a;
console.log(a); // undefined (declared, not assigned)

let b = null;
console.log(b); // null (intentionally empty)
```

**Hindi Summary:**
`undefined` matlab variable declare hua hai par abhi koi value assign nahi hui. `null` matlab jaan-boojhkar value ko empty rakha gaya hai.
