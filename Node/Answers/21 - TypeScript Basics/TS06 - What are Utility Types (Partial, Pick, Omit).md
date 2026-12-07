# TS6. What are Utility Types (Partial, Pick, Omit)?

**Interview Answer (Simple):**
Utility types are built-in TypeScript helpers that transform an existing type into a new one so you do not have to rewrite it.
`Partial<T>` makes every property optional, which is great for `PATCH` update payloads.
`Pick<T, Keys>` creates a smaller type with only the fields you choose, like taking just `id` and `name` from a `User`.
`Omit<T, Keys>` does the opposite—it keeps everything *except* the fields you exclude, like hiding `password` in an API response.

**Key Points:**
- `Partial<T>`: Makes all properties optional (`?`).
- `Pick<T, K>`: Selects only the specified keys from `T`.
- `Omit<T, K>`: Removes the specified keys from `T`.
- Other handy built-ins include `Required<T>`, `Readonly<T>`, and `Record<K, V>`.

**Example:**
```ts
interface User { id: number; name: string; email: string; password: string; }

type UpdateUser = Partial<User>;               // All fields optional
type UserPreview = Pick<User, "id" | "name">;  // Only id & name
type PublicUser = Omit<User, "password">;      // Everything except password
```

**Hindi Summary:**
Utility types TypeScript ke built-in helpers hain jo purane types se naye types banate hain.
`Partial<T>` sabhi fields ko optional bana deta hai (update APIs ke liye best).
`Pick` sirf chune hue fields rakhta hai, aur `Omit` bataye gaye fields (jaise `password`) ko hata deta hai.
