# JS11. What is the difference between forEach() and map()?

**Interview Answer (Simple):**
- **`forEach()`:** `forEach()` is a JS array method that iterates over each element of an array and executes a callback function for every element. It does not return a new array.
  - **Why we use `forEach()`:** We use `forEach()` when we want to loop through an array to perform actions, not to return data.
- **`map()`:** Iterates over each element, applies a transformation function, and returns a new array of the same length (so it can be chained with `.filter()` or `.reduce()`).

**Key Points:**
- `forEach()` returns `undefined`; `map()` returns a new array.
- Neither mutates the original array directly unless your callback modifies objects inside it.

**Example:**
```js
const nums = [1, 2, 3];

nums.forEach((n) => console.log(n * 2)); // logs 2, 4, 6 (returns undefined)
const doubled = nums.map((n) => n * 2);  // returns [2, 4, 6]
```

**Hindi Summary:**
`forEach()` sirf array par loop chalakar actions perform karne ke liye hota hai aur naya array return nahi karta (`undefined`). `map()` har element ko transform karke ek **naya array** return karta hai.
