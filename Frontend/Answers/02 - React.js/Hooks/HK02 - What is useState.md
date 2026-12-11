# HK02. What is useState?

**Interview Answer (Simple):**
`useState` is a hook that allows you to add state in a functional component.
It returns an array with 2 items:
- **1st:** Current value
- **2nd:** A function to update the current value
- **`initialValue`:** The starting value of the state (accepts any data type).

**Syntax & Example:**
```javascript
const [state, setState] = useState(initialValue);

// Example:
const [count, setCount] = useState(0);
// Functional update when depending on previous state:
setCount((prev) => prev + 1);
```

**Hindi Summary:**
`useState` functional component mein state add karne ka hook hai. Yeh 2 cheezein return karta hai: `[currentValue, updateFunction]`, aur `initialValue` mein koi bhi data type pass kar sakte hain.
