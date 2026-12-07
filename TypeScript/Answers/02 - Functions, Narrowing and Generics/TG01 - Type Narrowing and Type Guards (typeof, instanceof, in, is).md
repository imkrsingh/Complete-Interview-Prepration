# TG01. Type Narrowing and Type Guards (typeof, instanceof, in, is)

**Interview Answer (Simple):**
**Type Narrowing** is how TypeScript refines a broad type (like `string | number` or `unknown`) down to a specific type inside an `if` block. You do this using **Type Guards**:
- **`typeof`:** Checks primitives (`"string"`, `"number"`, `"boolean"`).
- **`instanceof`:** Checks class instances (`err instanceof Error`).
- **`in` operator:** Checks if a property exists on an object (`"role" in user`).
- **Custom Type Predicate (`param is Type`):** A reusable function that tells TypeScript what type a value is when it returns `true`.

**Key Points:**
- **Truthiness Narrowing:** `if (user)` removes `null` and `undefined`.
- **Custom Type Guard (`is`):** Essential when filtering arrays (`items.filter(isDefined)`) or validating `unknown` API errors.

**Example:**
```ts
function isErrorWithMessage(err: unknown): err is { message: string } {
  return typeof err === "object" && err !== null && "message" in err;
}

if (isErrorWithMessage(err)) {
  console.error(err.message); // Safely narrowed!
}
```

**Hindi Summary:**
Broad type (jaise `unknown` ya `string | number`) ko `if` check ke andar specific type mein badalna **Type Narrowing** kehlata hai—`typeof`, `instanceof`, `in`, aur custom `is` type guards se karte hain.
