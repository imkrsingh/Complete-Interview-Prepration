# JS4. What is the difference between == and ===?

**Interview Answer (Simple):**
`==` is the loose equality operator that compares values after converting their data types if they are different.
`===` is the strict equality operator that compares both value and data type without doing any type conversion.
In modern JavaScript, we almost always use `===` because it avoids unexpected type-conversion bugs.

**Key Points:**
- `==` performs type coercion (e.g., `"5" == 5` is `true`).
- `===` checks both value and type directly (e.g., `"5" === 5` is `false`).
- `==` can give surprising results like `0 == false` or `"" == false` being `true`.
- Using `===` makes comparisons predictable and safer.

**Example:**
```js
console.log(5 == "5");   // true (string "5" converted to number 5)
console.log(5 === "5");  // false (number vs string)
console.log(0 == false); // true
console.log(0 === false);// false
```

**Hindi Summary:**
`==` sirf value check karta hai aur zaroorat padne par data type convert kar deta hai.
`===` value aur data type dono check karta hai bina kisi conversion ke, isliye coding mein `===` use karna best hai.
