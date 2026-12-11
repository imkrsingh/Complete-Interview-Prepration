# JS33. Array Methods in JavaScript

**Interview Answer (Simple):**

1. **`find()`**
   - Returns only the **first** matching element. Returns `undefined` if no match is found.
2. **`findIndex()`**
   - Returns the index (number) of the first matching element. Returns `-1` if no match is found.
3. **`slice()`**
   - Returns a **new** array by copying a portion of an array (does not mutate original).
4. **`splice()`**
   - Adds, removes, or replaces elements in an array (**mutates** the original array).
5. **`sort()`**
   - Arranges array elements in ascending or descending order (**mutates** the original array; pass `(a, b) => a - b` for numbers).
6. **`some()`**
   - Returns `true` if **at least one** element satisfies the condition, otherwise `false`.
7. **`every()`**
   - Returns `true` only if **all** elements satisfy the condition, otherwise `false`.
8. **`includes()`**
   - Checks if an array contains a specific value and returns `true` or `false`.
9. **`indexOf()`**
   - Returns the first index of a value in the array, or `-1` if not found.
10. **`push()`**
    - Adds one or more elements to the **end** of an array (**mutates** original).
11. **`pop()`**
    - Removes and returns the **last** element of an array (**mutates** original).
12. **`unshift()`**
    - Adds one or more elements to the **beginning** of an array (**mutates** original).
13. **`shift()`**
    - Removes and returns the **first** element of an array (**mutates** original).
14. **`concat()`**
    - Merges two or more arrays and returns a **new** array without mutating originals.
15. **`join()`**
    - Converts all elements of an array into a **string**, separated by a given separator.
16. **`flat()`**
    - Flattens nested sub-arrays into a single array up to a specified depth.
17. **`flatMap()`**
    - Maps each element using a function and flattens the result by one level.
18. **`toSorted()` / `toReversed()` (ES2023)**
    - Modern **non-mutating** versions of `sort()` and `reverse()` that return a new array (safe for React state).

**Example:**
```js
const nums = [10, 20, 30, 40];

nums.find((n) => n > 15);          // 20
nums.findIndex((n) => n > 15);     // 1
nums.slice(1, 3);                  // [20, 30]
nums.some((n) => n > 35);          // true
nums.every((n) => n > 5);          // true
nums.includes(20);                 // true
nums.indexOf(30);                  // 2
nums.concat([50, 60]);             // [10, 20, 30, 40, 50, 60]
["a", "b", "c"].join("-");         // "a-b-c"
[1, [2, [3]]].flat(2);             // [1, 2, 3]
[10, 2, 5].sort((a, b) => a - b);  // [2, 5, 10]
```

**Hindi Summary:**
`find()` pehla match deta hai aur `findIndex()` uska index. `slice()` naya copy deta hai jabki `splice()` original array ko modify karta hai. `some()` (koi ek match), `every()` (sab match), `includes()` (hai ya nahi), `join()` (array se string), `flat()` (nested array seedha karna), aur `push`/`pop`/`shift`/`unshift` interviews mein sabse zyada pooche jaate hain.
