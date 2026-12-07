# TA04. Mapped Types and Template Literal Types

**Interview Answer (Simple):**
A **Mapped Type** loops over every key in a union (`[K in keyof T]`) to transform an existing object type—that's how `Partial<T>` and `Readonly<T>` are implemented. **Template Literal Types** build new string literal unions using backticks (`` `on${Capitalize<Event>}` ``), which is great for typing event names, CSS classes, or API routes.

**Key Points:**
- **Modifiers in Mapped Types:** Add/remove `readonly` or `?` using `+`/`-` (e.g., `-readonly`, `-?`).
- **Key Remapping (`as`):** Rename keys inside a mapped type (e.g., `[K in keyof T as \`get\${Capitalize<string & K>}\`]`).
- **Template Literal Helpers:** Built-in `Uppercase<S>`, `Lowercase<S>`, `Capitalize<S>`, `Uncapitalize<S>`.

**Example:**
```ts
type EventName = "click" | "hover";
type HandlerName = `on${Capitalize<EventName>}`; // "onClick" | "onHover"

type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};
```

**Hindi Summary:**
Mapped Types `keyof T` par loop karke naya object type banate hain (jaise `Partial` ya `Nullable<T>`). Template Literal Types backticks se string unions generate karte hain (jaise `"onClick" | "onHover"`).
