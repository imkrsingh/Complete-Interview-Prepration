# RC10. Controlled vs Uncontrolled Component and Form Inputs in React

**Interview Answer (Simple):**
- **Controlled Component (`useState`):** A form element whose value is controlled by React state.
- **Uncontrolled Component (`useRef`):** A form element whose value is managed by the DOM, accessed by React via `useRef` when needed.
- **Controlled component** -> React manages | **Uncontrolled** -> DOM manages.

**How to handle form inputs in React?**
We handle form inputs in React by using controlled components with state (`value`) and `onChange` events.

**Example:**
```jsx
// Controlled Component
function LoginForm() {
  const [email, setEmail] = useState("");
  return <input value={email} onChange={(e) => setEmail(e.target.value)} />;
}

// Uncontrolled Component
function QuickInput() {
  const ref = useRef(null);
  return <input ref={ref} defaultValue="" />;
}
```

**Hindi Summary:**
Controlled component mein input ki value React `useState` + `onChange` se control hoti hai. Uncontrolled component mein DOM khud value manage karta hai aur zaroorat padne par `useRef` se value padhte hain.
