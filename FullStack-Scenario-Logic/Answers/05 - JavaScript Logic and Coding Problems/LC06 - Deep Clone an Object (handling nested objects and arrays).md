# LC6. Deep Clone an Object (handling nested objects and arrays)

**Interview Answer (Simple):**
If an input is a primitive or `null`, I return it directly as the base case. Otherwise, I create a new array if `Array.isArray(obj)` is true, or a new plain object `{}`, and recursively call `deepClone` on every key or element. I can also mention `structuredClone()` as the built-in browser/Node solution, while recursion handles custom cases.

**Key Points:**
- Primitives and `null` are returned as-is (`typeof obj !== "object"`).
- Handle arrays separately with `Array.isArray(obj)` so they don't become `{}`.
- `JSON.parse(JSON.stringify())` fails on `Date`, `undefined`, and functions.
- Use a `WeakMap` in advanced cases to handle circular references.

**Example:**
```js
function deepClone(obj) {
  if (obj === null || typeof obj !== "object") return obj;
  if (obj instanceof Date) return new Date(obj);
  const copy = Array.isArray(obj) ? [] : {};
  for (const key of Object.keys(obj)) {
    copy[key] = deepClone(obj[key]);
  }
  return copy;
}
const orig = { a: 1, b: { c: [2, 3] } };
const cloned = deepClone(orig);
cloned.b.c.push(4);
console.log(orig.b.c, cloned.b.c); // [2, 3] [2, 3, 4]
```

**Hindi Summary:**
Recursion se deep clone karte hain: agar value primitive ya `null` hai toh wahi return karo, warna array ya object bana kar har property ko recursively copy karo. Modern JS mein `structuredClone()` bhi built-in milta hai.
