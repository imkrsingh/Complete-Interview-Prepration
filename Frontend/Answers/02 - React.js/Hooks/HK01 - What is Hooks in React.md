# HK01. What is Hooks in React?

**Interview Answer (Simple):**
**Hooks** are functions that allow functional components to have state, lifecycle methods, and other React features without using classes.

**Key Points:**
- Common Hooks: `useState`, `useEffect`, `useContext`, `useRef`, `useMemo`, `useCallback`, `useReducer`.
- **Rules of Hooks:** Only call Hooks at the **top level** (never inside loops/conditions) and only inside React function components or custom hooks.

**Example:**
```jsx
const [count, setCount] = useState(0);
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);
```

**Hindi Summary:**
Hooks aise functions hain jo functional components mein bina class likhe state, lifecycle aur React features use karne dete hain (jaise `useState`, `useEffect`, `useContext`, `useMemo`, `useCallback`).
