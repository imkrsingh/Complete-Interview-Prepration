# RN06. Concurrent Rendering, Automatic Batching & `useTransition` / `useDeferredValue`

**Interview Answer (Simple):**
Modern React (18 & 19) uses **Concurrent Rendering**, allowing React to interrupt low-priority UI updates so urgent user interactions (typing, clicking) stay smooth:
1. **Automatic Batching:** Multiple `setState` calls inside `setTimeout`, Promises, or native event handlers are automatically batched into a **single re-render** (not just inside React event handlers).
2. **`useTransition` / `startTransition`:** Marks a state update as **non-urgent** (e.g., filtering a huge list or switching tabs) so typing stays responsive; in React 19, `startTransition` also supports **`async` functions**.
3. **`useDeferredValue(value, initialValue)`:** Defers updating a derived value (like search results) until urgent renders finish; React 19 added an optional `initialValue` parameter for the initial render.

**Example:**
```jsx
const [isPending, startTransition] = useTransition();
const deferredQuery = useDeferredValue(query, "");

function handleSearch(e) {
  const val = e.target.value;
  setQuery(val); // urgent: update input immediately
  startTransition(() => setFiltered(filterBigList(val))); // non-urgent
}
```

**Hindi Summary:**
Modern React mein **Automatic Batching** Promises aur `setTimeout` ke andar bhi multiple state updates ko ek hi render mein batch karta hai. **`useTransition`** non-urgent updates (jaise heavy list filter) ko background mein run karta hai (React 19 mein async support ke saath), aur **`useDeferredValue`** slow UI updates ko defer karke typing smooth rakhta hai.
