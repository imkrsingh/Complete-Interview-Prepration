# JS10. What is the difference between map(), filter() and reduce()?

**Interview Answer (Simple):**
`map()`, `filter()`, and `reduce()` are array methods and also higher-order functions, because they take a function as an argument:
1. **`map()`:** `map()` is a higher-order array method that iterates over each element of an array, applies a transformation function, and returns a new array of the same length without mutating the original.
2. **`filter()`:** `filter()` is a higher-order array method that iterates over an array and returns a new array containing only elements that satisfy a given condition.
3. **`reduce()`:** `reduce()` is a higher-order array method that iterates over an array and reduces its elements into a single value by applying a reducer function with an accumulator.

**Key Points:**
- All three are **non-mutating** (they do not change the original array).
- `map()` -> same length (`[1, 2, 3]` -> `[2, 4, 6]`).
- `filter()` -> equal or smaller length (`[1, 2, 3]` -> `[2]`).
- `reduce()` -> single value (number, object, or array).

**Example:**
```js
const nums = [1, 2, 3, 4];

const doubled = nums.map((n) => n * 2);                  // [2, 4, 6, 8]
const evens   = nums.filter((n) => n % 2 === 0);         // [2, 4]
const sum     = nums.reduce((acc, n) => acc + n, 0);     // 10
```

**Hindi Summary:**
Teeno higher-order array methods hain jo original array ko change nahi karte: `map()` har element ko transform karke same length ka naya array deta hai, `filter()` condition pass karne wale elements ka naya array deta hai, aur `reduce()` accumulator se poora array ek single value mein reduce kar deta hai.
