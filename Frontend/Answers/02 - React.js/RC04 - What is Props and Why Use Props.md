# RC04. What is Props and Why Use Props?

**Interview Answer (Simple):**
**Props** (short for "properties") are used to pass data from a parent component to a child component in React.
- Props is **read-only**, meaning child components cannot modify props.
- **Data flow:** Supports one-way data binding (`parent -> child`).

**Why use Props?**
- Reusable components
- Dynamic UI

**Example:**
```jsx
function UserCard({ name, role }) {
  return <p>{name} - {role}</p>;
}

// Parent passes props
<UserCard name="Raj" role="Backend Dev" />
```

**Hindi Summary:**
Props (properties) parent component se child component ko data pass karne ke liye use hote hain. Yeh read-only hote hain (one-way data flow: `parent -> child`) aur components ko reusable aur dynamic banate hain.
