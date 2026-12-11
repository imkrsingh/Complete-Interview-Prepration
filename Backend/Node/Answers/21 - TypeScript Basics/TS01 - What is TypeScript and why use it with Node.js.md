# TS1. What is TypeScript and why use it with Node.js?

**Interview Answer (Simple):**
TypeScript is a superset of JavaScript that adds static types—meaning you can define whether a variable is a string, number, or a specific object shape.
It checks your code for type mistakes *before* you run it, then compiles down to plain JavaScript for Node.js.
In a Node.js backend, this catches bugs like `undefined` properties or wrong API payloads early in your editor.
It also gives great autocomplete and makes large codebases much easier to refactor safely.

**Key Points:**
- Catches type errors at compile time instead of crashing in production.
- Compiles to standard JavaScript so Node.js can run it anywhere.
- Improves developer experience with IDE autocomplete and self-documenting code.
- Helps teams safely change APIs, database models, and shared functions.

**Example:**
```ts
interface User { id: number; name: string; }

function greet(user: User): string {
  return `Hello, ${user.name}`;
}
```

**Hindi Summary:**
TypeScript JavaScript ka ek superset hai jo static types add karta hai aur run karne se pehle hi errors pakad leta hai.
Baad mein ye normal JavaScript mein compile ho jaata hai taaki Node.js ise chala sake.
Backend projects mein ye bugs kam karta hai aur autocomplete se coding fast aur safe banata hai.
