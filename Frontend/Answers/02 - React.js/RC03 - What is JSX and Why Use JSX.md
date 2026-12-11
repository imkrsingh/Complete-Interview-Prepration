# RC03. What is JSX and Why Use JSX?

**Interview Answer (Simple):**
**JSX** is a JavaScript syntax extension used in React that allows us to write HTML-like code inside JS.

**Why use JSX?**
- Easier to read & write
- Combine HTML & JS
- Dynamic content -> can use `{ }` to insert variables, expressions, or functions.

**Key Points:**
- Browsers don't understand JSX directly—tools like Babel/Vite transpile JSX into `React.createElement(...)`.
- Uses `className` instead of `class` and `htmlFor` instead of `for`.

**Example:**
```jsx
const name = "Aman";
const element = <h1 className="title">Hello, {name}!</h1>;
```

**Hindi Summary:**
JSX ek JavaScript syntax extension hai jo JS ke andar HTML-like code likhne deta hai. Yeh padhne/likhne mein aasaan hai aur `{ }` ke andar variables ya expressions daal kar dynamic UI banata hai.
