# OC5. Flatten a Nested Array

**Interview Answer (Simple):**
In modern JS, `arr.flat(Infinity)` flattens any depth in one call. In interviews when asked without `.flat()`, use recursion with `Array.isArray()` or an iterative stack to flatten nested arrays in O(n) time.

**Key Points:**
- `arr.flat(Infinity)` is built-in (ES2019), but interviewers usually want manual recursion.
- Use `Array.isArray(item)` to check if an element needs recursive flattening.
- For very deep arrays (stack overflow risk), use an iterative stack instead of recursion.

**Example:**
```js
function flatten(arr) {
  const res = [];
  for (const item of arr) {
    if (Array.isArray(item)) res.push(...flatten(item));
    else res.push(item);
  }
  return res;
}

console.log(flatten([1, [2, [3, 4], 5], 6])); // [1, 2, 3, 4, 5, 6]
console.log([1, [2, [3, 4]]].flat(Infinity)); // [1, 2, 3, 4]
```

**Hindi Summary:**
Built-in `arr.flat(Infinity)` se nested array ek line mein flatten ho jata hai. Manual approach mein `Array.isArray()` check karke recursion se har nested element ko result array mein push karte hain.
