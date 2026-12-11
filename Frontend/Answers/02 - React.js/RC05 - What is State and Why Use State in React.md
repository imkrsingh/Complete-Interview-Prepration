# RC05. What is State and Why Use State in React?

**Interview Answer (Simple):**
A **state** is an object that holds data that can change over time and affect the behavior of the component.
- State is **mutable** (changeable via its setter function).
- When state changes, the component **re-renders**.

**Why are we using state in React?**
- State helps make the UI dynamic and responsive to user actions.

**Example:**
```jsx
const [isOpen, setIsOpen] = useState(false);
return <button onClick={() => setIsOpen(!isOpen)}>{isOpen ? "Hide" : "Show"}</button>;
```

**Hindi Summary:**
State component ka internal data hota hai jo time ke saath badal sakta hai. State change hone par component automatically re-render hota hai, jisse UI user actions ke hisaab se dynamic banti hai.
