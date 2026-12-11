# RC17. What is Pure Component and Why Use It?

**Interview Answer (Simple):**
A **Pure Component** is a component that only re-renders when its props or state change (using shallow comparison).
Pure components in React are of two types:
1. **Class-based** -> using `React.PureComponent`
2. **Functional** -> using `React.memo`

**Why use Pure Component?**
We use Pure Components to improve performance by **preventing unnecessary re-renders**.

**Example:**
```jsx
// Functional Pure Component
const PriceTag = React.memo(({ price }) => <span>₹{price}</span>);
```

**Hindi Summary:**
Pure Component tabhi re-render hota hai jab uske props ya state change hon (class mein `React.PureComponent` aur function mein `React.memo` se banta hai), jisse unnecessary re-renders rukte hain aur performance badhti hai.
