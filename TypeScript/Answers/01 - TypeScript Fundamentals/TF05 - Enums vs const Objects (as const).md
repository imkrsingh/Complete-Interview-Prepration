# TF05. Enums vs const Objects (as const)

**Interview Answer (Simple):**
TypeScript **Enums** generate extra JavaScript runtime objects (IIFEs), and numeric enums have a famous gotcha where any random number can be assigned to them silently. Because of this, modern TypeScript teams prefer **String Union Types** or a plain **`as const` object**—which gives zero runtime overhead, clean JavaScript output, full autocomplete, and works seamlessly with Node's `--experimental-strip-types` and tree-shaking.

**Key Points:**
- **Enum Downside:** Emits extra JS code, numeric enums are unsafe, and nominal typing makes passing raw strings annoying.
- **`as const` Advantage:** Freezes object values to exact literals, zero extra runtime wrapper, and lets you derive a union type with `typeof OBJ[keyof typeof OBJ]`.

**Example:**
```ts
export const ROLES = {
  ADMIN: "admin",
  USER: "user",
} as const;

export type Role = (typeof ROLES)[keyof typeof ROLES]; // "admin" | "user"
```

**Hindi Summary:**
TS Enums extra JS runtime code generate karte hain aur numeric enums mein bugs aa sakte hain. Modern TS mein **`as const` object** ya **String Union** use karna best practice hai (zero overhead + type-safe).
