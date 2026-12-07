# OC3. Remove Duplicates and Count Frequency in Array

**Interview Answer (Simple):**
To remove duplicates cleanly, pass the array to `new Set(arr)` and spread it back into an array, or use a `Set` manually for O(n) time. To count element frequencies, iterate once with a plain object or `Map`, incrementing each key's count.

**Key Points:**
- `new Set(arr)` preserves insertion order and runs in O(n) time, O(n) space.
- Use `Map` over plain `{}` if keys can be numbers, objects, or `__proto__`.
- Handle empty arrays `[]` cleanly—both approaches return `[]` and `{}`.

**Example:**
```js
const nums = [1, 2, 2, 3, 1, 4];

const unique = [...new Set(nums)];
console.log(unique); // [1, 2, 3, 4]

const freq = nums.reduce((acc, n) => {
  acc[n] = (acc[n] || 0) + 1;
  return acc;
}, {});
console.log(freq); // { '1': 2, '2': 2, '3': 1, '4': 1 }
```

**Hindi Summary:**
Duplicates hatane ke liye `[...new Set(arr)]` sabse fast aur clean tareeka hai (O(n) time). Frequency count karne ke liye ek object ya `Map` bana kar array par ek loop chalate hain aur har element ka count `+1` karte hain.
