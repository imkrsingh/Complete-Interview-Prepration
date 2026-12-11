# JS29. What is Ternary Operator in JavaScript?

**Interview Answer (Simple):**
The **ternary operator** (`condition ? valueIfTrue : valueIfFalse`) is a shorthand for `if-else`. It evaluates a condition and returns one value if true and another if false.

**Key Points:**
- Very common in **React JSX** for conditional rendering (`{isLoggedIn ? <Dashboard /> : <Login />}`).
- Keep it simple—avoid deeply nested ternaries (`a ? b : c ? d : e`) as they hurt readability.

**Example:**
```js
const age = 20;
const status = age >= 18 ? "Adult" : "Minor";
console.log(status); // "Adult"
```

**Hindi Summary:**
Ternary operator (`condition ? trueVal : falseVal`) `if-else` ka shorthand hai jo condition check karke true ya false value return karta hai (React JSX mein bahut use hota hai).
