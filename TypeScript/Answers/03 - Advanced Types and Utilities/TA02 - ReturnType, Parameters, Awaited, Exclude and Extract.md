# TA02. ReturnType, Parameters, Awaited, Exclude and Extract

**Interview Answer (Simple):**
These utility types inspect functions, promises, and unions:
- **`ReturnType<F>`:** Extracts the return type of a function type (useful for Redux `RootState = ReturnType<typeof store.getState>`).
- **`Parameters<F>`:** Extracts a tuple of a function's parameter types.
- **`Awaited<T>`:** Unwraps a `Promise<T>` (even nested promises) to get the resolved value type.
- **`Exclude<U, M>` / `Extract<U, M>`:** Filters members out of or into a **union** type (while `Omit`/`Pick` work on **object** keys).

**Key Points:**
- **`Omit` vs `Exclude`:** Classic interview question! `Omit<Obj, "a">` removes keys from an **object**; `Exclude<"a" | "b" | "c", "a">` removes members from a **union**.
- **`Awaited<ReturnType<typeof fetchUser>>`:** Gets the exact resolved data type of an `async` function.

**Example:**
```ts
async function getUser() { return { id: 1, name: "Raj" }; }
type UserResult = Awaited<ReturnType<typeof getUser>>; // { id: number; name: string }

type NonNull<T> = Exclude<T, null | undefined>;
```

**Hindi Summary:**
`ReturnType` function ka return type, `Parameters` parameters tuple, aur `Awaited` Promise ke andar ka resolved type nikalta hai. `Exclude`/`Extract` unions par kaam karte hain (jabki `Omit`/`Pick` objects par).
