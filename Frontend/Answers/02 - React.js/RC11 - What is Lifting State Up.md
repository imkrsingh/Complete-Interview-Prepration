# RC11. What is Lifting State Up?

**Interview Answer (Simple):**
**Lifting state up** means moving state from a child component to its parent component using props, so multiple sibling components can share and stay in sync with the same data.

**Key Points:**
- Keeps a single source of truth in the closest common parent.
- Parent passes the state value and setter callback down via props.

**Example:**
```jsx
function Parent() {
  const [text, setText] = useState("");
  return (
    <>
      <InputBox value={text} onChange={setText} />
      <Preview text={text} />
    </>
  );
}
```

**Hindi Summary:**
Lifting state up ka matlab child component ki state ko uske parent component mein le jaana aur props se share karna, taaki sibling components same data sync mein use kar sakein.
