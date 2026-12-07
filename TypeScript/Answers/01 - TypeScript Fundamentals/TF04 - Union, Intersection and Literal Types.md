# TF04. Union, Intersection and Literal Types

**Interview Answer (Simple):**
- **Union Type (`A | B`):** A value can be **one of** several types (e.g., `string | number`).
- **Intersection Type (`A & B`):** Combines **all** properties of multiple types into one (e.g., `User & Timestamps`).
- **Literal Type:** Restricts a variable to exact specific values instead of any string/number—for example, `type Role = "admin" | "user" | "guest"`.

**Key Points:**
- **Union Safety:** With `string | number`, you can only call methods common to both (like `.toString()`) until you narrow the type.
- **Intersection Conflict:** Intersecting two incompatible primitives (`string & number`) produces `never`.
- **Literal Types:** Catch typos like `"admn"` at compile time without needing heavy Enums.

**Example:**
```ts
type HttpMethod = "GET" | "POST" | "DELETE"; // Literal + Union
type Timestamps = { createdAt: Date };
type User = { id: string; name: string } & Timestamps; // Intersection
```

**Hindi Summary:**
Union (`|`) matlab "inmein se koi ek", Intersection (`&`) matlab "dono ko milakar ek", aur Literal type matlab exact fixed values (jaise `"GET" | "POST"`).
