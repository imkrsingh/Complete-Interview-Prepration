# TG05. keyof, typeof and Indexed Access Types

**Interview Answer (Simple):**
- **`keyof T`:** Extracts a union of all property names of a type `T` (e.g., `keyof { id: string; age: number }` -> `"id" | "age"`).
- **`typeof value`:** Extracts the TypeScript type of a runtime JS variable, object, or function.
- **Indexed Access (`T[K]`):** Looks up the type of a specific property on `T` (e.g., `User["email"]` or `User[keyof User]`).

**Key Points:**
- **Single Source of Truth:** Combine `typeof` + `keyof` on a `const` object so you never duplicate types manually.
- **Generic Key Safety:** `function pick<T, K extends keyof T>(obj: T, key: K): T[K]` guarantees you can only pass valid keys and get the exact property type back.

**Example:**
```ts
const config = { port: 3000, env: "prod" } as const;
type Config = typeof config;          // { readonly port: 3000; readonly env: "prod" }
type ConfigKey = keyof typeof config; // "port" | "env"
type PortType = Config["port"];       // 3000
```

**Hindi Summary:**
`keyof` kisi type ki saari keys ka union nikalta hai, `typeof` runtime JS variable se TS type nikalta hai, aur `T["key"]` (Indexed Access) kisi specific property ka type nikalta hai.
