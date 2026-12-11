# RP01. How do you handle API errors?

**Interview Answer (Simple):**
To handle API errors cleanly in React:
1. Use `try-catch` with `async/await`.
2. Show **user-friendly error messages** in the UI.
3. Handle **loading states** properly (e.g., inside `finally`).
4. Use a **global error handler** with **Axios Interceptors** (e.g., for `401`, `403`, `500` errors).

**Example:**
```jsx
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);

async function fetchData() {
  try {
    setLoading(true);
    setError(null);
    const res = await axios.get("/api/users");
    setUsers(res.data);
  } catch (err) {
    setError(err.response?.data?.message || "Something went wrong. Please try again.");
  } finally {
    setLoading(false);
  }
}
```

**Hindi Summary:**
API errors handle karne ke liye `async/await` ke saath `try-catch` use karte hain, user ko clear error message dikhate hain, loading state manage karte hain (`finally` mein), aur global errors (`401`, `403`, `500`) ke liye Axios Interceptors use karte hain.
