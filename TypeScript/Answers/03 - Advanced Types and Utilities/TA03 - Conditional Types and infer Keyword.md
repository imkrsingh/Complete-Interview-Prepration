# TA03. Conditional Types and infer Keyword

**Interview Answer (Simple):**
A **Conditional Type** works like a ternary operator at the type level: `T extends U ? X : Y`. When combined with the **`infer`** keyword, you can extract (capture) a type from inside another type—for example, pulling `T` out of `Promise<T>`, `Array<T>`, or a function's return type.

**Key Points:**
- **Distributive Conditional Types:** When `T` is a naked union (`string | number`), `T extends U ? X : Y` distributes over each member individually.
- **How `ReturnType` and `Awaited` work:** They are built using `Conditional Types + infer` under the hood!

**Example:**
```ts
// Custom UnwrapArray<T>
type UnwrapArray<T> = T extends (infer U)[] ? U : T;

type A = UnwrapArray<string[]>; // string
type B = UnwrapArray<number>;   // number
```

**Hindi Summary:**
Conditional Types type-level `if/else` (`T extends U ? X : Y`) hote hain. `infer` keyword kisi wrapper type (jaise `Promise<T>` ya `T[]`) ke andar se inner type extract karne ke liye use hota hai.
