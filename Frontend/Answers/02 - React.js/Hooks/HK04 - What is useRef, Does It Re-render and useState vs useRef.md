# HK04. What is useRef, Does It Re-render and useState vs useRef?

**Interview Answer (Simple):**
`useRef` is a React Hook that allows you to persist a value across renders without causing re-renders and also to access DOM elements directly.
- **Does `useRef` cause re-render?** **No**, `useRef` does not cause a re-render when its value changes.

**Difference between `useState` and `useRef`:**
- **`useState`:**
  - Triggers re-renders when the value changes
  - Updates are asynchronous
  - Cannot access DOM directly
  - **Use case:** Form input, toggle, counter
- **`useRef`:**
  - Does not trigger re-renders when value changes
  - Updates are immediate (synchronous)
  - Can access DOM directly via `ref.current`
  - **Use case:** Focus input field, scroll

**Example:**
```jsx
const inputRef = useRef(null);
const focusInput = () => inputRef.current.focus();
```

**Hindi Summary:**
`useState` update hone par re-render karta hai (async update, UI state ke liye), jabki `useRef` bina re-render kiye turant (sync) update hota hai aur `ref.current` se direct DOM element (focus/scroll) access karne ke kaam aata hai.
