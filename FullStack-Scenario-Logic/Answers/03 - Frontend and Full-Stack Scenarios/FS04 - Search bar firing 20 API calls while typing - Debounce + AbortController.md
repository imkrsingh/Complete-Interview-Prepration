# FS04. Search bar firing 20 API calls while typing - Debounce + AbortController

**Interview Answer (Simple):**
If an API call fires on every keystroke, it overloads the server and causes race conditions where older slow responses overwrite newer ones. To fix this, we debounce the input by 300–500ms so the API only fires after the user pauses typing. We also pass an `AbortController` signal to `fetch` so any previous in-flight request gets cancelled when a new search starts.

**Key Points:**
- Debouncing reduces unnecessary network calls and saves backend/database load.
- `AbortController` prevents stale responses from updating the UI out of order (race conditions).
- Always clean up both the `setTimeout` and `controller.abort()` inside `useEffect` return.
- Ignore `AbortError` in the `catch` block so cancelled requests don't show error banners.

**Example:**
```jsx
useEffect(() => {
  const controller = new AbortController();
  const timer = setTimeout(() => {
    fetch(`/api/search?q=${query}`, { signal: controller.signal })
      .then(r => r.json()).then(setResults).catch(() => {});
  }, 400);
  return () => { clearTimeout(timer); controller.abort(); };
}, [query]);
```

**Hindi Summary:**
Har keystroke par API call hone se server load badhta hai aur purana response naye ko overwrite kar sakta hai.
Isliye 400ms ka debounce lagao aur `AbortController` se purani pending request ko cancel kar do.
