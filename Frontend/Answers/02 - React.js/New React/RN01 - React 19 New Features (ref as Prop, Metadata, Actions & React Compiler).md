# RN01. React 19 New Features (`ref` as Prop, Actions, Metadata & React Compiler)

**Interview Answer (Simple):**
**React 19** simplifies state updates, forms, refs, and performance with several built-in improvements:
1. **`ref` as a regular prop:** Function components can now accept `ref` directly as a prop — `forwardRef` is no longer needed in most cases. Refs can also return a **cleanup function**.
2. **Actions (`<form action={...}>`):** Async functions can be passed directly to `<form action={fn}>` or `useTransition`, with automatic pending state and error handling.
3. **`<Context>` as a Provider:** You can render `<ThemeContext value="dark">` directly instead of `<ThemeContext.Provider value="dark">`.
4. **Native Document Metadata:** `<title>`, `<meta>`, and `<link>` tags rendered inside components are automatically hoisted to `<head>`.
5. **React Compiler (opt-in):** Automatically memoizes components and values at build time, reducing the need for manual `useMemo`, `useCallback`, and `React.memo`.

**Key Points:**
- **No more `forwardRef` boilerplate:** `function MyInput({ placeholder, ref }) { return <input ref={ref} placeholder={placeholder} />; }`
- **Ref Cleanup:** `ref={(node) => { /* setup */ return () => { /* cleanup */ }; }}`
- **New Hooks:** `useActionState`, `useFormStatus`, `useOptimistic`, and the `use()` API (covered in `RN02`).

**Example:**
```jsx
// React 19: ref directly as a prop + Context without .Provider
function MyInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}

function App() {
  return (
    <ThemeContext value="dark">
      <title>Dashboard | MyApp</title>
      <MyInput placeholder="Enter name" />
    </ThemeContext>
  );
}
```

**Hindi Summary:**
**React 19** mein ab `forwardRef` ki zaroorat nahi (seedha `ref` prop ki tarah pass hota hai), `<Context.Provider>` ki jagah seedha `<Context value={...}>` likh sakte hain, `<form action={asyncFn}>` built-in hai, `<title>`/`<meta>` tags automatic `<head>` mein chale jaate hain, aur **React Compiler** automatic memoization kar deta hai.
