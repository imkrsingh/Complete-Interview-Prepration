# RC08. What is React Lifecycle and Its 3 Phases?

**Interview Answer (Simple):**
**React lifecycle** is the process of how a component is created, updated, and removed from the UI.

**Lifecycle Phases (3 phases):**
1. **Mounting:** Component is created and added to the DOM.
2. **Updating:** Component re-renders when state or props change.
3. **Unmounting:** Component is removed from the DOM.

**Lifecycle with `useEffect` (Functional Components):**
In functional components, React lifecycle is handled using `useEffect`:

```javascript
// 1. Mounting — runs once when component loads:
useEffect(() => {
  console.log("Component mounted");
}, []);

// 2. Updating — runs on initial mount AND whenever `state` changes:
useEffect(() => {
  console.log("State changed:", state);
}, [state]);

// 3. Unmounting — runs when component is removed:
useEffect(() => {
  return () => {
    console.log("Component unmounted");
  };
}, []);
```

**Hindi Summary:**
React lifecycle mein 3 phases hote hain: **Mounting** (DOM mein add hona), **Updating** (state/props badalne par re-render), aur **Unmounting** (DOM se remove hona). Functional components mein yeh teeno `useEffect` hook se handle hote hain.
