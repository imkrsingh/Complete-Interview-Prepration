# TS5. What are Union and Intersection Types?

**Interview Answer (Simple):**
A **Union type** (`|`) means a value can be *one of several* types—like `string | number`, similar to an "OR".
An **Intersection type** (`&`) combines multiple types into *one* type that must have all their properties, similar to an "AND".
Unions are great for flexible inputs or status strings like `'loading' | 'success' | 'error'`.
Intersections are great for merging objects, like adding timestamp fields to a user model.

**Key Points:**
- **Union (`A | B`):** Value can be either `A` or `B`; you narrow it with `typeof` or `in` before using specific properties.
- **Intersection (`A & B`):** Value must satisfy both `A` and `B` at the same time.
- Literal unions (`'admin' | 'user'`) are very clean for fixed options or states.
- Combining conflicting primitives like `string & number` results in `never`.

**Example:**
```ts
type Status = "pending" | "paid"; // Union (OR)

type Timestamps = { createdAt: Date };
type Order = { id: number; status: Status } & Timestamps; // Intersection (AND)

const order: Order = { id: 1, status: "paid", createdAt: new Date() };
```

**Hindi Summary:**
Union type (`|`) ka matlab "OR" hota hai—matlab value diye gaye types mein se koi ek ho sakti hai (jaise `string | number`).
Intersection type (`&`) ka matlab "AND" hota hai—ye do ya zyada types ki saari properties ko ek mein jod deta hai.
Status options ke liye Union aur objects merge karne ke liye Intersection use hota hai.
