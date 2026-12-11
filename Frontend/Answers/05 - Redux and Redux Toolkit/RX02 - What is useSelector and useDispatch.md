# RX02. What is useSelector and useDispatch?

**Interview Answer (Simple):**
`useSelector` is used to access Redux state, and `useDispatch` is used to trigger state changes.

**Easy to Remember:**
- **Selector** = Read (select)
- **Dispatch** = Update (send)

**Example:**
```jsx
import { useSelector, useDispatch } from "react-redux";
import { addItem } from "./cartSlice";

function CartButton() {
  const items = useSelector((state) => state.cart.items); // Read
  const dispatch = useDispatch();                        // Update
  return <button onClick={() => dispatch(addItem({ id: 1 }))}>Cart ({items.length})</button>;
}
```

**Hindi Summary:**
`useSelector` Redux store se state read (select) karne ke liye aur `useDispatch` action bhej kar state update karne ke liye use hota hai.
