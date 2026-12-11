# RP04. What is Virtualization in React?

**Interview Answer (Simple):**
**Virtualization** is a performance optimization technique where only the visible items in a large list are rendered instead of rendering the entire list. This reduces DOM nodes and improves application performance.

**Key Points:**
- **How it helps:** Reduces DOM nodes, memory usage, and lag when scrolling huge lists.
- **Example:** If a list has `10,000` items but only `20` are visible on the screen, virtualization renders only those `20` items.
- **Common React Libraries:**
  1. `react-window`
  2. `react-virtualized`

**Example:**
```jsx
import { FixedSizeList as List } from "react-window";

<List height={400} itemCount={10000} itemSize={35} width={300}>
  {({ index, style }) => <div style={style}>Row {index}</div>}
</List>
```

**Hindi Summary:**
Virtualization ek performance optimization technique hai jisme badi list ke saare items render karne ke bajaye sirf screen par dikhne wale (visible) items hi render kiye jaate hain (jaise 10,000 mein se sirf 20). Isse DOM nodes kam hote hain aur performance fast hoti hai (`react-window`, `react-virtualized`).
