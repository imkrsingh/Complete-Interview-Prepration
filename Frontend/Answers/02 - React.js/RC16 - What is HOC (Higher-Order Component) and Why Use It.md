# RC16. What is HOC (Higher-Order Component) and Why Use It?

**Interview Answer (Simple):**
A **Higher-Order Component (HOC)** is a function that takes a component and returns a new enhanced component.

**Why do we use HOC?**
We use HOC to **reuse common logic** across multiple components (e.g., authentication guards, logging, theming).

**Example:**
```jsx
function withAuth(Component) {
  return function Protected(props) {
    const isLoggedIn = Boolean(localStorage.getItem("token"));
    return isLoggedIn ? <Component {...props} /> : <p>Please login</p>;
  };
}

export default withAuth(Dashboard);
```

**Hindi Summary:**
HOC ek function hai jo ek component ko input lekar naya enhanced component return karta hai—multiple components mein common logic (jaise Auth check) reuse karne ke liye use hota hai.
