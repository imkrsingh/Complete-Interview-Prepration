# TS3. What is the difference between any and unknown?

**Interview Answer (Simple):**
Both `any` and `unknown` can hold any kind of value, like a string, number, or object.
`any` turns off TypeScript's type checking completely, so you can call any method on it without an error—which can crash at runtime.
`unknown` is the type-safe version: TypeScript forces you to check what the value actually is before you use it.
So you should always prefer `unknown` over `any` for external data like API responses or `JSON.parse()`.

**Key Points:**
- `any` disables type safety and lets bugs slip through to runtime.
- `unknown` requires type narrowing (like `typeof` or `instanceof`) before accessing properties or methods.
- `unknown` is ideal for untrusted inputs like request bodies or third-party data.
- Avoiding `any` keeps TypeScript's protection intact across your codebase.

**Example:**
```ts
let a: any = "hello";
a.toFixed(); // No TS error, crashes at runtime!

let b: unknown = "hello";
if (typeof b === "string") console.log(b.toUpperCase()); // Safe
```

**Hindi Summary:**
`any` aur `unknown` dono mein kisi bhi type ki value aa sakti hai, par dono ka behaviour alag hai.
`any` type checking band kar deta hai, jisse runtime par crash ho sakta hai, jabki `unknown` use karne se pehle type check karna zaroori hota hai.
Isliye safe code ke liye hamesha `any` ki jagah `unknown` use karna chahiye.
