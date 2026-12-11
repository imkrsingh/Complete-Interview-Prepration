# RC07. Function Component vs Class Component and Why Use Function Component?

**Interview Answer (Simple):**
- **Function Component:** A function component is a JS function that returns JSX and uses React Hooks to manage state and side effects.
- **Class Component:** A class component is a JS class that extends `React.Component` and uses state, props, and lifecycle methods to manage and render the UI.

**Why use Function Component?**
- Less code
- Hooks support
- No `this` keyword
- Better performance & readability
- Function components started as stateless (now stateful via Hooks), while class components are stateful via `this.state`.

**Example:**
```jsx
// Function Component (Modern React)
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

**Hindi Summary:**
Function Component ek simple JS function hai jo JSX return karta hai aur Hooks use karta hai. Class Component `React.Component` extend karta hai. Function Component kam code, Hooks support, no `this` keyword, aur better readability ki wajah se use karte hain.
