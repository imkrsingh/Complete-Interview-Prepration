# RC12. What is React.memo and How Does It Work?

**Interview Answer (Simple):**
`React.memo` is a Higher-Order Component (HOC) that memoizes a component. It prevents re-render if props haven't changed (using shallow comparison).
- **Purpose:** Component optimization — skip unnecessary re-renders.

**Example:**
```jsx
const UserRow = React.memo(function UserRow({ name }) {
  return <li>{name}</li>;
});
// Re-renders ONLY when `name` prop changes!
```

**Hindi Summary:**
`React.memo` ek HOC hai jo component ko memoize karta hai—agar props change nahi hue toh parent ke re-render hone par bhi child component re-render nahi hota.
