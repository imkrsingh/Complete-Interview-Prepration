# T1. What is Unit Testing?

**Interview Answer (Simple):**
Unit testing means testing one small piece of code, like a single function or service method, completely on its own. We do not connect to a real database or call real external APIs; instead, we replace those dependencies with fake mocks. Because nothing touches the network or disk, unit tests run in milliseconds and give the same result every time. They help us catch logic bugs early before code reaches production.

**Key Points:**
- Tests one function, helper, or service method in complete isolation.
- Replaces databases and external APIs with mocks or stubs so tests stay fast.
- Follows the AAA pattern: Arrange inputs, Act (call function), Assert the output.
- Great for business logic, calculations, validators, and utility functions.
- Does not check if routes, middleware, and real DB queries work together.

**Example:**
```js
test('calculates 20% discount correctly', () => {
  const result = applyDiscount(1000, 20); // Arrange & Act
  expect(result).toBe(800);               // Assert
});
```

**Hindi Summary:**
Unit testing ka matlab code ke ek chhote hisse (ek single function ya service method) ko alag se test karna hai.
Isme real database ya external API use nahi karte, balki unhe mock kar dete hain taaki tests milliseconds mein aur reliably chalein.
Ye business logic aur calculations ke bugs jaldi pakadne ke liye best hai.
