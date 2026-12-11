# HK08. What is Custom Hook, Why Use It and Examples?

**Interview Answer (Simple):**
A **Custom Hook** is a reusable function in React (starting with `use`) that allows you to use built-in hooks (like `useState`, `useEffect`) and share logic across components.
- **Why use Custom Hook?** To reuse logic and simplify components.
- **Have you used custom hooks?** Yes—for example, `useFetch` (API fetching + loading/error) and `useToggle` (boolean modal/dropdown state).

**Example:**
```jsx
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = () => setValue((v) => !v);
  return [value, toggle];
}
```

**Hindi Summary:**
Custom Hook ek reusable `use...` function hai jo built-in hooks (`useState`, `useEffect`) ko wrap karke components ke beech logic share karta hai—jaise `useFetch` aur `useToggle`.
