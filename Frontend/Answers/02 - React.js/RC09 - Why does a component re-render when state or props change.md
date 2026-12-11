# RC09. Why does a component re-render when state or props change?

**Interview Answer (Simple):**
A component re-renders when state or props change because React needs to update the UI with the new data. New data means updated values of state or props.

**Key Points:**
- On re-render, React runs the component function again, creates a new Virtual DOM, diffs it with the old one, and updates only what changed in the Real DOM.
- When a parent re-renders, child components also re-render by default unless wrapped in `React.memo`.

**Example:**
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  // Clicking calls setCount -> React re-renders Counter with new count
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

**Hindi Summary:**
Jab state ya props badalte hain toh component ke paas naya data aata hai—isliye UI ko naye data ke hisaab se update karne ke liye React component ko re-render karta hai.
