# HK07. `useMemo` vs `useCallback` (with Real-World Examples)

**Interview Answer (Simple):**
`useMemo` and `useCallback` are React hooks used for performance optimization:
- **`useMemo` -> memoizes values:** Memoizes the result of an expensive calculation so it only recomputes when its dependencies change, avoiding unnecessary recalculation.
- **`useCallback` -> memoizes functions:** Stores a function and returns the same function reference across renders (unless dependencies change), which helps improve performance when passing callbacks to child components.

**Real-World Examples:**
- **`useMemo`:** Used to optimize UI rendering by memoizing computed data:
  - Filtering and searching data in tables
  - Sorting large lists
  - Preparing display data from API responses
- **`useCallback`:** Used to keep function references stable:
  - Action buttons like edit, delete, and submit
  - Passing handlers to reusable components
  - Fetching data functions inside `useEffect`

**Example:**
```jsx
const filteredUsers = useMemo(
  () => users.filter((u) => u.name.toLowerCase().includes(query.toLowerCase())),
  [users, query]
);

const handleDelete = useCallback((id) => {
  deleteUser(id);
}, []);
```

**Hindi Summary:**
`useMemo` expensive calculation ka **result (value)** memoize karta hai (jaise table filter/sort ya API response transform karna), jabki `useCallback` **function reference** ko stable rakhta hai (jaise edit/delete handlers reusable child components ko pass karna ya `useEffect` mein fetch function use karna).
