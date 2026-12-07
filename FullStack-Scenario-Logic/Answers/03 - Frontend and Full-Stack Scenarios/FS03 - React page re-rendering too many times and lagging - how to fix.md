# FS03. React page re-rendering too many times and lagging - how to fix

**Interview Answer (Simple):**
Too many re-renders usually happen when parent state updates too often, context values change on every render, or heavy calculations run inside the render body. First, I profile the page using React DevTools Profiler to see which component is rendering and why. Then I move state down to smaller child components, wrap expensive calculations in `useMemo`, stabilize callbacks with `useCallback`, and use `React.memo` on heavy pure components.

**Key Points:**
- Push state as close as possible to the component that actually uses it (state colocation).
- Split large Contexts (e.g. `AuthContext` vs `ThemeContext`) so unrelated updates don't re-render everything.
- Memoize Context `value` with `useMemo` so consumers don't re-render on parent renders.
- Use virtualization (`react-window`) for rendering huge lists (1,000+ rows).

**Example:**
```jsx
const filtered = useMemo(
  () => items.filter(i => i.name.includes(query)),
  [items, query]
);
const handleClick = useCallback((id) => selectItem(id), []);

return <HeavyList data={filtered} onClick={handleClick} />;
```

**Hindi Summary:**
Jab parent state ya context baar-baar change hota hai toh poora React page re-render hoke lag karne lagta hai.
Ise fix karne ke liye React DevTools Profiler se check karo, state ko neeche shift karo, aur `useMemo`/`useCallback` use karo.
