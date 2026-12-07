# TF06. Type Inference, Type Assertions (as) and satisfies Operator

**Interview Answer (Simple):**
**Type Inference** means TypeScript automatically figures out types from values (`const x = 5` is inferred as `number`) so you don't have to annotate everything. **Type Assertion (`value as User`)** forces TypeScript to treat a value as a specific type—avoid overusing it because it can lie to the compiler. The modern **`satisfies` operator** validates that an object matches a type **without losing the exact inferred literal types** of its properties.

**Key Points:**
- **`as` Assertion:** Use sparingly (e.g., `document.getElementById("root") as HTMLElement`); never use `as any` to silence real bugs.
- **Non-null Assertion (`!`):** Tells TS "trust me, this isn't null"—prefer optional chaining (`?.`) or `if` checks instead.
- **`satisfies`:** Checks type validity while keeping narrow autocomplete (e.g., knowing `palette.red` is `[255, 0, 0]`, not `string | number[]`).

**Example:**
```ts
const routes = {
  home: "/",
  login: "/login",
} satisfies Record<string, string>;

routes.home.startsWith("/"); // Validated AND keeps exact "/" literal type!
```

**Hindi Summary:**
TypeScript khud se types infer kar leta hai. `as` zabardasti type batane ke liye hota hai (carefully use karein), jabki `satisfies` type check bhi karta hai aur exact literal autocomplete bhi bachaye rakhta hai.
