# RC20. What is Reconciliation?

**Interview Answer (Simple):**
**Reconciliation** is the process React uses to compare the old UI (previous Virtual DOM) with the new UI (updated Virtual DOM) and update **only** what changed in the Real DOM.

**Key Points:**
- Uses a fast **$O(n)$ diffing algorithm** based on element types and **`key`** props in lists.
- If two elements have different types (`<div>` -> `<span>`), React replaces the subtree; if the same type, it updates only changed attributes/props.

**Example:**
```jsx
// Keys let Reconciliation match exact items without re-creating unchanged rows
{items.map((item) => <Row key={item.id} item={item} />)}
```

**Hindi Summary:**
Reconciliation woh process hai jismein React purane Virtual DOM ko naye Virtual DOM se compare (diff) karta hai aur sirf badle hue part ko Real DOM mein update karta hai.
