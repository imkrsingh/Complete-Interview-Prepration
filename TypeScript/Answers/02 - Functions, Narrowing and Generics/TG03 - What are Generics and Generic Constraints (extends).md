# TG03. What are Generics and Generic Constraints (extends)

**Interview Answer (Simple):**
**Generics (`<T>`)** let you write reusable functions, interfaces, and React components that work with **any** type while still preserving full type safety (unlike `any`, which loses the type). **Generic Constraints (`<T extends ...>`)** restrict what types `T` can be—for example, `<T extends { id: string }>` ensures the passed object definitely has an `id` property.

**Key Points:**
- **Preserves Input-to-Output Type:** `identity<T>(val: T): T` knows that passing a `User` returns a `User`.
- **Common Real-World Uses:** Generic API response wrappers (`ApiResponse<T>`), React `<Select<T> />` components, and `getProperty<T, K extends keyof T>(obj: T, key: K)`.
- **Default Generic Type:** `<T = unknown>` lets callers omit `<T>` when not needed.

**Example:**
```ts
interface ApiResponse<T> {
  success: boolean;
  data: T;
}

function getById<T extends { id: string }>(items: T[], id: string): T | undefined {
  return items.find((item) => item.id === id);
}
```

**Hindi Summary:**
Generics (`<T>`) reusable code likhne dete hain bina type safety khoye (jaise `ApiResponse<T>`). `extends` se constraint lagate hain ki `T` mein kam se kam kuch specific properties zaroor hon.
