# TP04. Runtime Validation with Zod and z.infer (TypeScript + API Safety)

**Interview Answer (Simple):**
TypeScript disappears at runtime—so if an external client sends `{ age: "not-a-number" }` to your Express API, TypeScript alone cannot stop it. **Zod** solves this by validating data at **runtime** and automatically generating the **TypeScript type** from the same schema using **`z.infer<typeof Schema>`**. That gives you a single source of truth for both compile-time types and runtime API/env validation.

**Key Points:**
- **Zero Duplication:** Write one Zod schema; derive the TS type with `z.infer`—never maintain separate interfaces and validators.
- **Where to Use Zod:** Express `req.body` / `req.query`, `process.env` startup validation, LLM Structured Outputs, and React Hook Form (`zodResolver`).
- **`.safeParse()` vs `.parse()`:** `.safeParse()` returns `{ success, data, error }` cleanly without throwing exceptions.

**Example:**
```ts
import { z } from "zod";

const CreateUserSchema = z.object({
  email: z.string().email(),
  age: z.number().int().min(18),
});

type CreateUserDto = z.infer<typeof CreateUserSchema>; // { email: string; age: number }
```

**Hindi Summary:**
TypeScript runtime par nahi chalta, isliye API `req.body` ya `process.env` validate karne ke liye **Zod** use karte hain. `z.infer<typeof Schema>` se ek hi schema se runtime validation aur TS type dono mil jaate hain.
