# LC5. Retry an Async API Call N Times on Failure

**Interview Answer (Simple):**
I write an `async` helper that loops up to `retries` times and wraps the async function call inside a `try/catch` block. If it succeeds, I return the result immediately. If it fails and attempts remain, I wait briefly (optionally with exponential backoff) and try again; if all attempts fail, I throw the last error.

**Key Points:**
- Use a `for` loop with `try/catch` for clean, readable retry logic.
- Add a small delay between retries (e.g., `delay * attempt`) to avoid hammering the server.
- Only retry transient failures (network errors, 5xx), not 4xx client errors in production.

**Example:**
```js
const wait = (ms) => new Promise((r) => setTimeout(r, ms));
async function retry(fn, retries = 3, delay = 200) {
  for (let i = 1; i <= retries; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === retries) throw err;
      await wait(delay * i);
    }
  }
}
let count = 0;
retry(async () => { if (++count < 3) throw new Error("Fail"); return "OK"; })
  .then(console.log); // "OK"
```

**Hindi Summary:**
Ek `for` loop aur `try/catch` use karke `N` times retry karte hain. Fail hone par thoda wait (backoff) karke dubara try karte hain, aur aakhri attempt bhi fail ho toh error throw kar dete hain.
