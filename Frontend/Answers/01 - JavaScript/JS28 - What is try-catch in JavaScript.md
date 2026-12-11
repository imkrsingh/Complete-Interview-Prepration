# JS28. What is try-catch in JavaScript?

**Interview Answer (Simple):**
`try...catch` is used to handle runtime errors in JS so the program doesn't crash.
- **Why use it?** `try` tests risky code, and `catch` handles errors without crashing the program.

**Key Points:**
- Optional **`finally`** block runs always (whether an error occurred or not)—great for closing loaders or connections.
- Works with `async/await` to catch rejected Promises cleanly.

**Example:**
```js
try {
  const data = JSON.parse(rawInput);
  console.log(data);
} catch (err) {
  console.error("Invalid JSON:", err.message);
} finally {
  console.log("Cleanup done");
}
```

**Hindi Summary:**
`try...catch` JS mein runtime errors handle karne ke liye use hota hai taaki program crash na ho: `try` mein risky code run hota hai aur error aane par `catch` use gracefully handle kar leta hai.
