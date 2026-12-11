# HK05. What is `useContext`, Why and How to Use It?

**Interview Answer (Simple):**
`useContext` is a React hook used to share data globally between components without **prop drilling** (`parent -> child -> grandchild`).

**What problem does `useContext` solve?**
- `useContext` solves the problem of **prop drilling** (passing data down through multiple intermediate components that do not need it).

**How to Use `useContext`:**
1. Create a context using `createContext()`.
2. Wrap parent/app components with `<MyContext.Provider value={...}>`.
3. Access the data in any child component using `useContext(MyContext)`.

**Use Cases:**
1. Theme management (dark/light mode)
2. Authentication data (current user)

**Example:**
```jsx
const ThemeContext = createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Navbar />
    </ThemeContext.Provider>
  );
}

function Navbar() {
  const theme = useContext(ThemeContext);
  return <div>Current theme: {theme}</div>;
}
```

**Hindi Summary:**
`useContext` React hook global data (jaise theme ya auth user) ko components ke beech bina **prop drilling** (`parent -> child -> grandchild`) ke share karne ke liye use hota hai. Pehle `createContext` se context banate hain, fir `Provider` se wrap karte hain, aur child mein `useContext` se data access karte hain.
