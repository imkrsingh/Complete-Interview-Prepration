# RC13. How to do performance optimization in React?

**Interview Answer (Simple):**
To optimize performance in React and avoid unnecessary re-renders or slow initial loads, use:
1. **`useMemo`** — memoizes expensive computed values
2. **`useCallback`** — memoizes function references
3. **`React.memo`** — prevents unnecessary child component re-renders when props haven't changed
4. **Lazy Loading** (`React.lazy` + `Suspense`) — loads heavy components/images only when needed

**Key Points:**
- Also use **Virtualization** (`react-window`) for huge lists (1,000+ rows) and stable `key`s (`item.id`).

**Example:**
```jsx
const HeavyChart = React.lazy(() => import("./HeavyChart"));
```

**Hindi Summary:**
React performance optimize karne ke 4 main tarike hain: `useMemo` (values), `useCallback` (functions), `React.memo` (components), aur **Lazy Loading** (heavy components/images zaroorat par load karna).
