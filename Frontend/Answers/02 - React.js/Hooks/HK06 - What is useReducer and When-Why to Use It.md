# HK06. What is useReducer and When-Why to Use It?

**Interview Answer (Simple):**
`useReducer` is a React hook used to manage complex state logic using **actions** and **reducer** functions. It is similar to Redux.

**When/why should we use `useReducer`?**
1. When state has multiple related values
2. When state updates are complex
3. When the next state depends on the previous state

**Example:**
```jsx
function reducer(state, action) {
  switch (action.type) {
    case "inc": return { count: state.count + 1 };
    case "dec": return { count: state.count - 1 };
    default: return state;
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
```

**Hindi Summary:**
`useReducer` complex state logic ko actions aur reducer function ke through manage karne ka hook hai (Redux jaisa). Jab state mein multiple related values hon ya next state previous state par depend kare, tab yeh best hai.
