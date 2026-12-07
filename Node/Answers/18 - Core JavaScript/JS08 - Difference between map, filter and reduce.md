# JS8. What is the difference between map, filter, and reduce?

**Interview Answer (Simple):**
`map`, `filter`, and `reduce` are array methods that transform or summarize arrays without changing the original array.
`map` transforms every item and returns a new array of the same length.
`filter` picks only the items that pass a condition, and `reduce` combines all items into a single value like a sum or an object.

**Key Points:**
- `map`: transforms each element -> returns a new array of equal length.
- `filter`: keeps elements returning `true` -> returns a new array (same or shorter length).
- `reduce`: accumulates elements with an accumulator -> returns a single value (number, object, etc.).
- All three are immutable (they do not mutate the original array).

**Example:**
```js
const nums = [1, 2, 3, 4];
const doubled = nums.map(n => n * 2);           // [2, 4, 6, 8]
const evens = nums.filter(n => n % 2 === 0);    // [2, 4]
const sum = nums.reduce((acc, n) => acc + n, 0);// 10
```

**Hindi Summary:**
`map` har element ko badal kar naya array deta hai, `filter` condition pass karne wale elements chhant kar naya array deta hai, aur `reduce` poore array ko jod kar ek single value bana deta hai.
Teeno original array ko change nahi karte.
