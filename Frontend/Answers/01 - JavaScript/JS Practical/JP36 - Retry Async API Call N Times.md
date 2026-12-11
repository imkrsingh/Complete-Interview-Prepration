# JP36. Retry Async API Call N Times

**Interview Answer (Simple):**
Write an `async` function that runs `await fn()` inside `try-catch`. If it fails and `retries > 0`, recursively call `retry(fn, retries - 1)`; otherwise throw the error.

**Code:**
```javascript
async function retry(fn, retries = 3) {
  try {
    return await fn();
  } catch (err) {
    if (retries <= 0) {
      throw err;
    }
    return retry(fn, retries - 1);
  }
}
```

**Hindi Summary:**
`try-catch` mein `await fn()` chalate hain; agar error aaye aur `retries > 0` ho toh recursively `retry(fn, retries - 1)` call karte hain, warna error throw kar dete hain.
