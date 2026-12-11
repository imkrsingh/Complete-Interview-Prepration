# JS17. What is Type Coercion?

**Interview Answer (Simple):**
Type Coercion is the automatic or implicit conversion of a value from one data type to another by JavaScript during operations or comparisons. For example, adding a number to a string converts the number into a string, while subtracting them converts the string into a number. Understanding coercion explains quirks in loose equality (`==`), `+` vs `-`, and truthy/falsy conditions.

**Key Points:**
- **Implicit Coercion:** Done automatically by JS (e.g., `"5" + 2` -> `"52"`, `"5" - 2` -> `3`).
- **Explicit Conversion:** Done intentionally by the developer (`Number("5")`, `String(10)`, `Boolean(1)`).
- Happens in `==` comparisons, arithmetic operators, and `if` conditions (truthy/falsy).
- Prefer `===` and explicit conversions to avoid subtle coercion bugs.

**Example:**
```js
console.log("5" + 2);  // "52" (number 2 coerced to string)
console.log("5" - 2);  // 3    (string "5" coerced to number)
console.log(true + 1); // 2    (true coerced to 1)
console.log(Boolean("")); // false (explicit conversion)
```

**Hindi Summary:**
Type Coercion ka matlab hai jab JavaScript kisi operation ya comparison ke dauran ek data type ko automatically doosre data type mein convert kar deta hai. Jaise `"5" + 2` mein `2` string ban kar `"52"` deta hai, jabki `"5" - 2` mein `"5"` number ban kar `3` deta hai.
