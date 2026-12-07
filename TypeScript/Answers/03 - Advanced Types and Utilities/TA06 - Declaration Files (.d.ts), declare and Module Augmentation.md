# TA06. Declaration Files (.d.ts), declare and Module Augmentation

**Interview Answer (Simple):**
A **`.d.ts` (Declaration File)** contains only TypeScript type definitions with zero runtime JavaScript—used to give types to plain JS libraries (like `@types/express`). The **`declare`** keyword tells TypeScript *"this global variable or module exists at runtime (e.g., `window.analytics` or `*.css`), trust me."* **Module Augmentation** lets you extend an existing library's types—most famously adding `req.user` to Express's `Request` interface.

**Key Points:**
- **`@types/*` (DefinitelyTyped):** Community `.d.ts` packages for untyped npm libraries.
- **Module Augmentation:** Uses `declare module "express-serve-static-core"` + Declaration Merging on `interface Request`.
- **`env.d.ts`:** Declare `process.env` keys (`NodeJS.ProcessEnv`) for autocomplete on environment variables.

**Example:**
```ts
// types/express.d.ts
import "express";

declare module "express-serve-static-core" {
  interface Request {
    user?: { id: string; role: "admin" | "user" };
  }
}
```

**Hindi Summary:**
`.d.ts` files mein sirf type definitions hoti hain (JS runtime code nahi). `declare` se global variables/modules batate hain, aur **Module Augmentation** se Express ke `Request` mein `req.user` jaisi custom properties add karte hain.
