# JS09. What is the difference between == and ===?

**Interview Answer (Simple):**
Both are comparison operators in JS:
- **`==`:** Is a loose equality operator; checks only values (performs type coercion).
- **`===`:** Is a strict equality operator; checks both value and type.

**Key Points:**
- `5 == "5"` is `true` (string `"5"` is coerced to number `5`), whereas `5 === "5"` is `false`.
- Always prefer **`===`** to avoid unexpected type coercion bugs.

**Example:**
```js
console.log(5 == "5");   // true (loose: value only)
console.log(5 === "5");  // false (strict: value + type)
console.log(null == undefined);  // true
console.log(null === undefined); // false
```

**Hindi Summary:**
`==` loose equality operator hai jo sirf values check karta hai (type convert karke), jabki `===` strict equality operator hai jo **value aur type dono** check karta hai.
