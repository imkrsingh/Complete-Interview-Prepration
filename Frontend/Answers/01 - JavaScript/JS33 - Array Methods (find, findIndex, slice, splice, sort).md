# JS33. Array Methods (find, findIndex, slice, splice, sort)

**Interview Answer (Simple):**
1. **`find()`:** Returns only the **first** matching element. Returns `undefined` if no match is found.
2. **`findIndex()`:** Returns the index (number). Returns `-1` if no match is found.
3. **`slice()`:** Returns a **new** array by copying a portion of an array (non-mutating).
4. **`splice()`:** Used to add, remove, or replace elements in an array (**mutates** original array).
5. **`sort()`:** Arranges array elements in a specific order (ascending or descending; **mutates** original array).

**Key Points:**
- **Immutability in React:** Prefer `slice()` or `toSorted()` instead of `splice()` / `sort()` directly on React state arrays.
- **`sort()` Gotcha:** `[10, 2].sort()` sorts as strings (`[10, 2]`)—always pass `(a, b) => a - b` for numbers!

**Example:**
```js
const nums = [10, 20, 30, 40];
nums.find((n) => n > 15);        // 20
nums.findIndex((n) => n > 15);   // 1
nums.slice(1, 3);                // [20, 30] (original unchanged)
nums.splice(1, 1, 99);           // removes 20, inserts 99 at index 1
[10, 2, 5].sort((a, b) => a - b); // [2, 5, 10]
```

**Hindi Summary:**
`find()` pehla matching element deta hai, `findIndex()` uska index (`-1` agar na mile). `slice()` bina original badle naya array copy deta hai, `splice()` array mein add/remove/replace karta hai, aur `sort((a,b) => a-b)` ascending order mein sort karta hai.
