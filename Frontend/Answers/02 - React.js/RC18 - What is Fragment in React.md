# RC18. What is Fragment in React?

**Interview Answer (Simple):**
A **Fragment** (`<>...</>` or `<React.Fragment>`) in React groups multiple elements without adding extra DOM nodes.

**Why use Fragment?**
Avoid extra wrapper `<div>` DOM nodes (keeps HTML clean and prevents breaking Flexbox/Grid/table layouts).

**Example:**
```jsx
function UserInfo() {
  return (
    <>
      <h2>Raj</h2>
      <p>Backend Developer</p>
    </>
  );
}
```

**Hindi Summary:**
Fragment (`<>...</>`) multiple elements ko group karta hai bina extra `<div>` DOM node add kiye—jisse DOM clean rehta hai aur CSS layouts break nahi hote.
