# TA01. Built-in Utility Types (Partial, Required, Pick, Omit, Record)

**Interview Answer (Simple):**
TypeScript includes built-in **Utility Types** to transform existing types without duplicating code:
- **`Partial<T>`:** Makes all properties optional (great for `PATCH /users/:id` update payloads).
- **`Required<T>`:** Makes all optional properties required.
- **`Pick<T, K>`:** Keeps only the listed keys (e.g., `Pick<User, "id" | "name">`).
- **`Omit<T, K>`:** Removes specific keys (e.g., `Omit<User, "password">` before sending API responses).
- **`Record<K, V>`:** Builds an object type with keys `K` and values `V`.

**Key Points:**
- **DRY Types:** Derive DTOs (CreateUserDto, UpdateUserDto, PublicUser) from one base `User` type.
- **`Partial<T>` is shallow:** Nested objects inside `T` stay required unless you write a recursive `DeepPartial<T>`.

**Example:**
```ts
interface User { id: string; name: string; email: string; password: string; }

type PublicUser = Omit<User, "password">;
type UpdateUserDto = Partial<Pick<User, "name" | "email">>;
```

**Hindi Summary:**
`Partial` sab fields optional karta hai (update API ke liye), `Required` sab required, `Pick` sirf selected fields rakhta hai, `Omit` sensitive fields (jaise `password`) hatata hai, aur `Record<K, V>` key-value map banata hai.
