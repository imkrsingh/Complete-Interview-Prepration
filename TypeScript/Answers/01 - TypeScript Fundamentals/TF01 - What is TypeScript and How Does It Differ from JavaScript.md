# TF01. What is TypeScript and How Does It Differ from JavaScript

**Interview Answer (Simple):**
**TypeScript** is a statically typed superset of JavaScript developed by Microsoft that adds compile-time type checking and better IDE autocomplete. Every valid JavaScript file is valid TypeScript, and when you compile TypeScript (`tsc`), all type annotations are erased and it outputs clean JavaScript that runs in browsers or Node.js. It catches bugs like `undefined is not a function`, typos in property names, and wrong API payloads *before* the code ever runs.

**Key Points:**
- **Compile-time vs Runtime:** TypeScript checks types at **compile time**; it has zero runtime overhead because types are stripped out.
- **Better Refactoring:** Renaming an interface field updates or flags every affected file across your backend/frontend.
- **Note on Runtime:** TypeScript does **not** validate incoming HTTP `req.body` at runtime—pair it with **Zod** for API validation.

**Example:**
```ts
function greet(name: string): string {
  return `Hello, ${name}`;
}
// greet(123); // Compile-time Error!
```

**Hindi Summary:**
TypeScript JavaScript ka typed version hai jo code run hone se pehle (compile time par) type bugs aur typos pakad leta hai. Compile hone ke baad types hat jaate hain aur normal JavaScript hi run hoti hai.
