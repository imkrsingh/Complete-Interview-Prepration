# HK03. What is `useEffect`, Side Effects and Dependency Array?

**Interview Answer (Simple):**
`useEffect` is a React Hook that allows functional components to perform **side effects** and manage lifecycle behavior after rendering.

**What are side effects?**
Side effects are actions that happen after rendering, such as:
1. API calls
2. Direct DOM manipulation
3. Using Timers/Interval — `setTimeout` / `setInterval`
4. Subscriptions

**Dependency array in `useEffect`:**
Dependency array controls **when** the effect runs:
1. **Empty (`[]`)** -> runs **once** after first render (Mounting)
2. **With value (`[state]`)** -> runs when that value changes (Updating)
3. **No array** -> runs on **every render**

**Example:**
```jsx
useEffect(() => {
  const timer = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(timer); // cleanup on unmount
}, []);
```

**Hindi Summary:**
`useEffect` functional components mein rendering ke baad **side effects** (API calls, DOM manipulation, timers, subscriptions) aur lifecycle handle karne ke liye use hota hai. Dependency array: empty `[]` (sirf first render par), `[value]` (value change par), aur no array (har render par chalta hai).
