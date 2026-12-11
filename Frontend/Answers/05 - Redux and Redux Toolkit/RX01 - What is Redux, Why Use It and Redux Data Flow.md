# RX01. What is Redux, Why Use It and Redux Data Flow?

**Interview Answer (Simple):**
**Redux** is a state management library used to manage and share global application state in a predictable way.
- **What problem does Redux solve?** Managing and sharing global state in large applications, and avoiding **prop drilling**.
- **Small apps** -> `useState` / `useContext`; **Large apps** -> Redux.

**Why do we use Redux?**
- Avoid prop drilling
- Share data across multiple components easily
- Better for large & complex applications

**Redux Data Flow (One-Way / Unidirectional):**
`UI -> Action -> Reducer -> Store -> UI`
1. Component dispatches an action (using `useDispatch`).
2. Action describes what happened.
3. Reducer receives the action.
4. Reducer creates a new state.
5. Store stores the updated state.
6. Component reads state using `useSelector`.
7. UI re-renders automatically.

**Example:**
```jsx
dispatch(increment()); // 1. Action -> 2. Reducer -> 3. Store
const count = useSelector((state) => state.counter.value); // 4. UI updates
```

**Hindi Summary:**
Redux global state ko predictable tarike se manage karta hai aur **prop drilling** se bachata hai. Ismein one-way data flow hota hai: `UI -> Action -> Reducer -> Store -> UI`. Chhoti apps mein `useContext` kaafi hai, badi apps mein Redux best hai.
