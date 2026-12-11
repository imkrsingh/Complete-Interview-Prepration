# RN08. React 19 Breaking Changes & Removed APIs (Migration Guide)

**Interview Answer (Simple):**
When upgrading to **React 19**, several legacy APIs and patterns were removed or changed:
1. **Removed `ReactDOM.render` & `ReactDOM.hydrate`:** Must use `createRoot` and `hydrateRoot` from `react-dom/client`.
2. **Removed `propTypes` and `defaultProps` on Function Components:** Use TypeScript interfaces and ES6 default parameters (`function Btn({ size = "md" })`) instead.
3. **Removed String Refs (`ref="myInput"`):** Replaced by callback refs or `useRef`.
4. **Removed `ReactDOM.findDOMNode`:** Use `useRef` directly on DOM elements.
5. **`useRef()` Requires an Argument in TypeScript:** Must pass an initial value like `useRef(null)` or `useRef<HTMLInputElement>(null)`.
6. **Removed Legacy Context (`contextTypes` / `getChildContext`):** Use `createContext` + `useContext` (or `use()`).

**Example:**
```jsx
// Old (removed in React 19)
Btn.defaultProps = { label: "Save" };

// New React 19 / Modern pattern
function Btn({ label = "Save" }) {
  return <button>{label}</button>;
}
```

**Hindi Summary:**
React 19 mein purane APIs hata diye gaye hain: `ReactDOM.render` ki jagah `createRoot`, `propTypes`/`defaultProps` (function components par) ki jagah TypeScript + default parameters, string refs aur `findDOMNode` ki jagah `useRef`, aur TypeScript mein `useRef(null)` mein initial argument dena zaroori hai.
