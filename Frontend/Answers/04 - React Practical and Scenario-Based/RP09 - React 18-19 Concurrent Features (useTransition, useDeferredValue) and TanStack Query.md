# RP09. React 18-19 Concurrent Features (useTransition, useDeferredValue) and TanStack Query

**Interview Answer (Simple):**
- **`useTransition`:** Marks a state update (like filtering 10,000 rows) as **non-urgent**, keeping typing in the input box super responsive while React renders the heavy list in the background (`isPending` shows a subtle indicator).
- **`useDeferredValue`:** Defers updating a derived value (like search results) so urgent UI updates finish first—great when you don't own the `setState` call.
- **TanStack Query (React Query) vs Redux:** Redux is for **client UI state**; TanStack Query is purpose-built for **server/API state**—giving automatic caching, background refetching, deduplication, stale-while-revalidate, retries, and pagination out of the box.

**Key Points:**
- **React 18 Automatic Batching:** Multiple `setState` calls inside `setTimeout` or `fetch` now batch into a single re-render automatically.
- **Why TanStack Query?** Eliminates 80% of manual `useEffect + loading + error + Redux thunk` boilerplate.

**Example:**
```jsx
const [isPending, startTransition] = useTransition();
const handleSearch = (val) => {
  setInput(val); // Urgent: update input immediately
  startTransition(() => setFiltered(heavyFilter(val))); // Non-urgent
};
```

**Hindi Summary:**
`useTransition` aur `useDeferredValue` heavy UI updates ko non-urgent mark karke typing ko lag-free rakhte hain. Server API data (caching, retries, refetching) ke liye manual `useEffect`/Redux ke bajay **TanStack Query** best hai.
