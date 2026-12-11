# JS14. What is Shallow Copy and Deep Copy?

**Interview Answer (Simple):**
- **Shallow Copy:** Creates a new object or array, but nested objects still share the same reference. So changes in nested data affect the original (`{ ...obj }`, `Object.assign()`, `[...arr]`).
- **Deep Copy:** Creates a completely new object/array, including all nested objects. So changes do not affect the original (`structuredClone(obj)`).

**Key Points:**
- `structuredClone(obj)` is the modern built-in deep copy method in JS (handles nested objects, arrays, `Date`, `Map`, `Set`).
- `JSON.parse(JSON.stringify(obj))` also deep copies plain JSON, but drops functions, `undefined`, and `Date` types.

**Example:**
```js
const user = { name: "Raj", address: { city: "Delhi" } };

const shallow = { ...user };
shallow.address.city = "Mumbai"; // Mutates user.address.city too!

const deep = structuredClone(user);
deep.address.city = "Pune";      // Original stays safe!
```

**Hindi Summary:**
**Shallow Copy** naya object/array banata hai par nested objects same reference share karte hain (nested change original ko affect karta hai). **Deep Copy** (`structuredClone`) nested objects ki bhi nayi copy banata hai.
