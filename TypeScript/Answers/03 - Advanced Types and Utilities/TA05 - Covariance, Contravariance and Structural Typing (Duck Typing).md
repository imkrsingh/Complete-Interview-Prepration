# TA05. Covariance, Contravariance and Structural Typing (Duck Typing)

**Interview Answer (Simple):**
TypeScript uses **Structural Typing** ("Duck Typing"): two types are compatible if their **shapes** match, even if their names differ (unlike Java/C# nominal typing). **Covariance** means a subtype is assignable to a supertype (e.g., `Dog[]` can be read as `Animal[]`, or function return types). **Contravariance** applies to **function parameters** under `strictFunctionTypes`: a function expecting a broader parameter (`(a: Animal) => void`) can safely replace one expecting `(d: Dog) => void`, but not the reverse.

**Key Points:**
- **Structural Typing:** `{ id: 1, name: "A" }` matches `interface User { id: number }`—extra properties are allowed unless it's a fresh object literal (excess property check).
- **Simulating Nominal Types (Branding):** Use branded types (`type UserId = string & { __brand: "UserId" }`) so you don't accidentally pass an `OrderId` to `getUser(userId)`.

**Example:**
```ts
type UserId = string & { readonly __brand: unique symbol };
type OrderId = string & { readonly __brand: unique symbol };
// Prevents mixing UserId and OrderId even though both are strings!
```

**Hindi Summary:**
TypeScript **Structural Typing** follow karta hai—naam nahi, object ka shape match hona chahiye. Return types **covariant** hote hain aur function parameters (`strictFunctionTypes` mein) **contravariant** hote hain.
