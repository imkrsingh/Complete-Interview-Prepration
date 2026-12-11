# JS16. What are JavaScript Data Types?

**Interview Answer (Simple):**
JavaScript has 8 built-in data types divided into two categories: **7 Primitive types** and **1 Non-Primitive (Reference) type**. Primitive types are immutable and stored/copied by value, while Objects are mutable and stored/copied by reference. Because JavaScript is dynamically typed, variables can hold values of any type without explicit type annotations.

**Key Points:**
- **7 Primitives:** `String`, `Number`, `BigInt`, `Boolean`, `undefined`, `null`, and `Symbol`.
- **1 Non-Primitive:** `Object` (which includes plain objects, Arrays, Functions, Dates, Maps, Sets).
- Primitives are compared by value; Objects are compared by reference.
- `typeof` checks the type of a value (with quirks like `typeof null === "object"` and `typeof fn === "function"`).

**Example:**
```js
const str = "Hello";       // String
const num = 42;            // Number
const big = 900719925474n; // BigInt
const ok = true;           // Boolean
let u;                     // undefined
const empty = null;        // null
const id = Symbol("id");   // Symbol
const obj = { a: 1 };      // Object
```

**Hindi Summary:**
JavaScript mein total 8 data types hote hain: 7 Primitive (`String`, `Number`, `BigInt`, `Boolean`, `undefined`, `null`, `Symbol`) jo immutable hote hain aur by-value copy hote hain, aur 1 Non-Primitive (`Object`, jisme Arrays aur Functions bhi aate hain) jo by-reference kaam karta hai.
