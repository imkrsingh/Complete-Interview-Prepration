# TP05. Common TypeScript Errors and Tricky Interview Questions

**Interview Answer (Simple):**
Interviewers love asking about classic TypeScript gotchas:
1. **Why is `Object.keys(obj)` typed as `string[]` instead of `(keyof T)[]`?** Because TypeScript uses **structural typing**, so an object at runtime might hold extra properties not listed in the interface.
2. **Why does `catch (err)` type `err` as `unknown`?** Because in JS anyone can `throw "a string"` or `throw null`, not just `Error` instances—so you must check `err instanceof Error` first.
3. **Excess Property Checking:** Assigning a fresh object literal `{ id: 1, extra: 2 }` to `User` fails, while assigning a variable `const x = { id: 1, extra: 2 }; const u: User = x;` succeeds due to structural typing.

**Key Points:**
- **Typing `catch (err)`:** Always narrow with `if (err instanceof Error) return err.message`.
- **Array `.filter(Boolean)` gotcha:** In older TS (<5.5), `arr.filter(Boolean)` didn't narrow out `null`/`undefined`; TS 5.5+ automatically infers type predicates for `.filter()`!

**Example:**
```ts
try {
  riskyCall();
} catch (err: unknown) {
  const msg = err instanceof Error ? err.message : "Unknown error";
  console.error(msg);
}
```

**Hindi Summary:**
Classic TS interview questions: `Object.keys` structural typing ki wajah se `string[]` deta hai, `catch (err)` mein `err` `unknown` hota hai (kyunki JS mein kuch bhi throw ho sakta hai), aur fresh object literals par excess property check lagta hai.
