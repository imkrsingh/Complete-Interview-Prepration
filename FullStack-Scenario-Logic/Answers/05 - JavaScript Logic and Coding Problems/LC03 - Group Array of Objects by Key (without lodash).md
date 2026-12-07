# LC3. Group Array of Objects by Key (without lodash)

**Interview Answer (Simple):**
I use `Array.prototype.reduce()` starting with an empty object `{}` as the accumulator. For each item in the array, I read the value of the target key, create an empty array under that key if it doesn't exist yet, and push the item into it. In modern Node.js (Node 21+) or modern browsers, I can also mention `Object.groupBy()`.

**Key Points:**
- `reduce()` handles grouping in a single `O(n)` pass.
- Initialize `acc[groupKey] = acc[groupKey] || []` before pushing.
- Mention `Object.groupBy(arr, item => item[key])` as the built-in modern alternative.

**Example:**
```js
function groupBy(arr, key) {
  return arr.reduce((acc, item) => {
    const groupKey = item[key];
    if (!acc[groupKey]) acc[groupKey] = [];
    acc[groupKey].push(item);
    return acc;
  }, {});
}
const users = [{ name: "Aman", role: "dev" }, { name: "Riya", role: "qa" }, { name: "Raj", role: "dev" }];
console.log(groupBy(users, "role"));
// { dev: [{ name: "Aman", role: "dev" }, { name: "Raj", role: "dev" }], qa: [{ name: "Riya", role: "qa" }] }
```

**Hindi Summary:**
`reduce()` aur ek empty object `{}` use karke `O(n)` mein grouping ho jaati hai. Har item ki key check karo—agar array nahi bana hai toh banao aur item push kar do.
