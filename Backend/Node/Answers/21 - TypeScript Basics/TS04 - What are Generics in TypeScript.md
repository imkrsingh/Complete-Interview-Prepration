# TS4. What are Generics in TypeScript?

**Interview Answer (Simple):**
Generics let you write reusable functions, classes, or types that work with many data types while keeping full type safety.
Instead of hardcoding `string` or `number`—or losing safety with `any`—you use a type placeholder like `<T>`.
When you call the function, TypeScript remembers the exact type you passed in and checks the return value.
They are super common in API wrappers, arrays (`Array<T>`), and `Promise<T>`.

**Key Points:**
- Act like type variables (`<T>`) passed into functions, interfaces, or classes.
- Avoid duplicating the same logic for different types.
- Preserve exact input-to-output type relationships, unlike `any`.
- Can be constrained using `extends` (e.g., `<T extends { id: number }>`).

**Example:**
```ts
function wrapInArray<T>(value: T): T[] {
  return [value];
}

const nums = wrapInArray<number>(42);   // number[]
const text = wrapInArray("hello");      // string[] (inferred)
```

**Hindi Summary:**
Generics (`<T>`) humein aise reusable functions aur types banane dete hain jo alag-alag data types ke saath bina type safety khoye kaam karein.
Isse baar-baar ek hi logic alag types ke liye likhna nahi padta aur `any` use karne ki zaroorat bhi nahi padti.
Jaise `Promise<User>` ya `Array<string>` generics ke common examples hain.
