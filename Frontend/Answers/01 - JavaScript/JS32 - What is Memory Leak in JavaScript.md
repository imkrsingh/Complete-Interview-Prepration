# JS32. What is Memory Leak in JavaScript?

**Interview Answer (Simple):**
A **memory leak** in JS occurs when memory that is no longer needed is not released, causing the application's memory usage to grow over time.

**Why it matters:**
- Slows down the application
- Causes performance issues
- Can crash the browser or app

**Common causes:**
- Uncleared timers (`setInterval`, `setTimeout`)
- Event listeners not removed
- Forgotten global variables or detached DOM references

**Example:**
```js
// Always clean up timers & listeners in React useEffect
useEffect(() => {
  const id = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(id); // prevents memory leak!
}, []);
```

**Hindi Summary:**
Memory leak tab hota hai jab unused memory release nahi hoti aur app ki RAM badhti jaati hai—jisse app slow ya crash ho sakti hai. Iske common reasons uncleared `setInterval`/`setTimeout` aur unremoved event listeners hain.
