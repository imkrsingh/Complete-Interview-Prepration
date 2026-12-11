# JS12. What is Spread Operator and Rest Operator?

**Interview Answer (Simple):**
- **Rest Operator (`...`):** Rest operator is used to collect multiple values into a single array. It is mainly used in function parameters and destructuring to handle an unknown number of arguments.
- **Spread Operator (`...`):** Spread operator is used to expand an array or object into individual elements. It is commonly used to copy, merge, or pass values.

**Key Points:**
- **Rest** = *Collect* into an array (`function sum(...nums)` or `const [first, ...rest] = arr`).
- **Spread** = *Expand* out of an array/object (`[...a, ...b]` or `{ ...user, role: "admin" }`).
- Spread creates a **shallow copy** (nested objects still share references).

**Example:**
```js
// Rest: collects arguments into an array
function sum(...nums) {
  return nums.reduce((a, b) => a + b, 0);
}

// Spread: expands arrays/objects to copy or merge
const arr1 = [1, 2];
const arr2 = [...arr1, 3, 4]; // [1, 2, 3, 4]
const user = { name: "Raj" };
const updated = { ...user, active: true };
```

**Hindi Summary:**
**Rest (`...`)** multiple values ko ek single array mein collect karta hai (function parameters & destructuring mein). **Spread (`...`)** array ya object ko individual elements mein expand karta hai (copy, merge, ya arguments pass karne ke liye).
