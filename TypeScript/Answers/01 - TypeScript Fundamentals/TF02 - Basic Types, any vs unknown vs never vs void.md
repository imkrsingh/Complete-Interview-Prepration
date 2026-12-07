# TF02. Basic Types, any vs unknown vs never vs void

**Interview Answer (Simple):**
- **`any`:** Turns off type checking completely—dangerous because you can call anything on it without compiler errors.
- **`unknown`:** The **type-safe** alternative to `any`. You can assign anything to `unknown`, but TypeScript forces you to **narrow/check its type** before using it.
- **`void`:** Used for functions that don't return a meaningful value (`console.log`, Express route handlers).
- **`never`:** Represents values that **never** occur—like a function that always throws an error, an infinite loop, or an exhaustive `switch` check.

**Key Points:**
- **Always prefer `unknown` over `any`** for `JSON.parse()`, `catch (err)`, or third-party data.
- **`never` for Exhaustiveness:** Assigning an unhandled `switch` case to `const _exhaustive: never = x` catches missing union cases at compile time.

**Example:**
```ts
let a: any = "hi";
a.toFixed(); // No TS error, crashes at runtime!

let b: unknown = "hi";
// b.toUpperCase(); // TS Error: check type first!
if (typeof b === "string") b.toUpperCase(); // Safe!

function fail(msg: string): never {
  throw new Error(msg);
}
```

**Hindi Summary:**
`any` type checking band kar deta hai (avoid karein). `unknown` safe hai—use karne se pehle type check karna padta hai. `void` matlab function kuch return nahi karta, aur `never` matlab function kabhi return hi nahi hota (error throw / infinite loop).
