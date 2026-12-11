# RC15. How to call API in React?

**Interview Answer (Simple):**
We usually call APIs in React using **`useEffect`** with **`fetch`** or **`axios`** (and in modern production apps, libraries like TanStack Query / RTK Query for caching).

**Key Points:**
- Always track `loading` and `error` states alongside `data`.
- Use an `AbortController` inside `useEffect` cleanup to cancel in-flight requests if the component unmounts.

**Example:**
```jsx
useEffect(() => {
  axios.get("/api/users")
    .then((res) => setUsers(res.data))
    .catch((err) => setError(err.message));
}, []);
```

**Hindi Summary:**
React mein APIs usually `useEffect` hook ke andar `fetch` ya `axios` se call karte hain, aur saath mein `loading` aur `error` state handle karte hain.
