# ⚡ TypeScript — Complete Cheat Sheet (24 Q&As)

> Every single question from **TypeScript** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - TypeScript Fundamentals

### 1. [TF01. What is TypeScript and How Does It Differ from JavaScript](../TypeScript/Answers/01%20-%20TypeScript%20Fundamentals/TF01%20-%20What%20is%20TypeScript%20and%20How%20Does%20It%20Differ%20from%20JavaScript.md)
**TypeScript** is a statically typed superset of JavaScript developed by Microsoft that adds compile-time type checking and better IDE autocomplete. Every valid JavaScript file is valid TypeScript, and when you compile TypeScript (`tsc`), all type annotations are erased and it outputs clean JavaScript that runs in browsers or Node.js. It catches bugs like `undefined is not a function`, typos in property names, and wrong API payloads *before* the code ever runs.

**Key Points:**
- **Compile-time vs Runtime:** TypeScript checks types at **compile time**; it has zero runtime overhead because types are stripped out.
- **Better Refactoring:** Renaming an interface field updates or flags every affected file across your backend/frontend.
- **Note on Runtime:** TypeScript does **not** validate incoming HTTP `req.body` at runtime—pair it with **Zod** for API validation.

**Example:**
```ts
function greet(name: string): string {
  return `Hello, ${name}`;
}
// greet(123); // Compile-time Error!
```

**Hindi Recall:** TypeScript JavaScript ka typed version hai jo code run hone se pehle (compile time par) type bugs aur typos pakad leta hai. Compile hone ke baad types hat jaate hain aur normal JavaScript hi run hoti hai.

### 2. [TF02. Basic Types, any vs unknown vs never vs void](../TypeScript/Answers/01%20-%20TypeScript%20Fundamentals/TF02%20-%20Basic%20Types%2C%20any%20vs%20unknown%20vs%20never%20vs%20void.md)
- **`any`:** Turns off type checking completely—dangerous because you can call anything on it without compiler errors.
- **`unknown`:** The **type-safe** alternative to `any`. You can assign anything to `unknown`, but TypeScript forces you to **narrow/check its type** before using it.
- **`void`:** Used for functions that don't return a meaningful value (`console.log`, Express route handlers).
- **`never`:** Represents values that **never** occur—like a function that always throws an error, an infinite loop, or an exhaustive `switch` check.

**Hindi Recall:** `any` type checking band kar deta hai (avoid karein). `unknown` safe hai—use karne se pehle type check karna padta hai. `void` matlab function kuch return nahi karta, aur `never` matlab function kabhi return hi nahi hota (error throw / infinite loop).

### 3. [TF03. type vs interface (When to Use Which)](../TypeScript/Answers/01%20-%20TypeScript%20Fundamentals/TF03%20-%20type%20vs%20interface%20(When%20to%20Use%20Which).md)
Both `type` and `interface` define the shape of objects in TypeScript, and for most object shapes they behave identically. The key differences:
- **`interface`** supports **Declaration Merging** (defining the same interface name twice merges them—used by Express/library types) and uses `extends` for inheritance.
- **`type`** (Type Alias) is more flexible—it can represent **Unions (`string | number`)**, **Primitives**, **Tuples**, and **Mapped/Conditional types**, which `interface` cannot.

**Hindi Recall:** `interface` object shapes aur Declaration Merging (`extends`) ke liye best hai. `type` zyada flexible hai kyunki woh Unions (`|`), Tuples aur Mapped types bhi bana sakta hai.

### 4. [TF04. Union, Intersection and Literal Types](../TypeScript/Answers/01%20-%20TypeScript%20Fundamentals/TF04%20-%20Union%2C%20Intersection%20and%20Literal%20Types.md)
- **Union Type (`A | B`):** A value can be **one of** several types (e.g., `string | number`).
- **Intersection Type (`A & B`):** Combines **all** properties of multiple types into one (e.g., `User & Timestamps`).
- **Literal Type:** Restricts a variable to exact specific values instead of any string/number—for example, `type Role = "admin" | "user" | "guest"`.

**Hindi Recall:** Union (`|`) matlab "inmein se koi ek", Intersection (`&`) matlab "dono ko milakar ek", aur Literal type matlab exact fixed values (jaise `"GET" | "POST"`).

### 5. [TF05. Enums vs const Objects (as const)](../TypeScript/Answers/01%20-%20TypeScript%20Fundamentals/TF05%20-%20Enums%20vs%20const%20Objects%20(as%20const).md)
TypeScript **Enums** generate extra JavaScript runtime objects (IIFEs), and numeric enums have a famous gotcha where any random number can be assigned to them silently. Because of this, modern TypeScript teams prefer **String Union Types** or a plain **`as const` object**—which gives zero runtime overhead, clean JavaScript output, full autocomplete, and works seamlessly with Node's `--experimental-strip-types` and tree-shaking.

**Hindi Recall:** TS Enums extra JS runtime code generate karte hain aur numeric enums mein bugs aa sakte hain. Modern TS mein **`as const` object** ya **String Union** use karna best practice hai (zero overhead + type-safe).

### 6. [TF06. Type Inference, Type Assertions (as) and satisfies Operator](../TypeScript/Answers/01%20-%20TypeScript%20Fundamentals/TF06%20-%20Type%20Inference%2C%20Type%20Assertions%20(as)%20and%20satisfies%20Operator.md)
**Type Inference** means TypeScript automatically figures out types from values (`const x = 5` is inferred as `number`) so you don't have to annotate everything. **Type Assertion (`value as User`)** forces TypeScript to treat a value as a specific type—avoid overusing it because it can lie to the compiler. The modern **`satisfies` operator** validates that an object matches a type **without losing the exact inferred literal types** of its properties.

**Hindi Recall:** TypeScript khud se types infer kar leta hai. `as` zabardasti type batane ke liye hota hai (carefully use karein), jabki `satisfies` type check bhi karta hai aur exact literal autocomplete bhi bachaye rakhta hai.

## 02 - Functions, Narrowing and Generics

### 7. [TG01. Type Narrowing and Type Guards (typeof, instanceof, in, is)](../TypeScript/Answers/02%20-%20Functions%2C%20Narrowing%20and%20Generics/TG01%20-%20Type%20Narrowing%20and%20Type%20Guards%20(typeof%2C%20instanceof%2C%20in%2C%20is).md)
**Type Narrowing** is how TypeScript refines a broad type (like `string | number` or `unknown`) down to a specific type inside an `if` block. You do this using **Type Guards**:
- **`typeof`:** Checks primitives (`"string"`, `"number"`, `"boolean"`).
- **`instanceof`:** Checks class instances (`err instanceof Error`).
- **`in` operator:** Checks if a property exists on an object (`"role" in user`).
- **Custom Type Predicate (`param is Type`):** A reusable function that tells TypeScript what type a value is when it returns `true`.

**Hindi Recall:** Broad type (jaise `unknown` ya `string | number`) ko `if` check ke andar specific type mein badalna **Type Narrowing** kehlata hai—`typeof`, `instanceof`, `in`, aur custom `is` type guards se karte hain.

### 8. [TG02. Discriminated Unions (Tagged Unions) in TypeScript](../TypeScript/Answers/02%20-%20Functions%2C%20Narrowing%20and%20Generics/TG02%20-%20Discriminated%20Unions%20(Tagged%20Unions)%20in%20TypeScript.md)
A **Discriminated Union** is a union of object types that all share one common literal property (the "tag" or "discriminant"), like `status: "loading" | "success" | "error"` or `type: "LOGIN" | "LOGOUT"`. When you `switch` or `if` on that shared tag, TypeScript automatically knows which exact fields exist in each branch—making API responses, Redux reducers, and React state super clean and bug-free.

**Hindi Recall:** Discriminated Union mein har object type ke paas ek common literal tag (jaise `status: "success" | "error"`) hota hai. `switch` lagate hi TypeScript khud samajh jaata hai ki us branch mein kaunse fields available hain.

### 9. [TG03. What are Generics and Generic Constraints (extends)](../TypeScript/Answers/02%20-%20Functions%2C%20Narrowing%20and%20Generics/TG03%20-%20What%20are%20Generics%20and%20Generic%20Constraints%20(extends).md)
**Generics (`<T>`)** let you write reusable functions, interfaces, and React components that work with **any** type while still preserving full type safety (unlike `any`, which loses the type). **Generic Constraints (`<T extends ...>`)** restrict what types `T` can be—for example, `<T extends { id: string }>` ensures the passed object definitely has an `id` property.

**Hindi Recall:** Generics (`<T>`) reusable code likhne dete hain bina type safety khoye (jaise `ApiResponse<T>`). `extends` se constraint lagate hain ki `T` mein kam se kam kuch specific properties zaroor hon.

### 10. [TG04. Function Overloads and Optional or Default Parameters](../TypeScript/Answers/02%20-%20Functions%2C%20Narrowing%20and%20Generics/TG04%20-%20Function%20Overloads%20and%20Optional%20or%20Default%20Parameters.md)
**Function Overloads** let one function accept different combinations of argument types and return a different, exact return type for each—without writing multiple separate functions. You declare one or more **overload signatures** above a single **implementation signature** (which is hidden from callers). For simpler cases, **optional parameters (`name?: string`)** or **default parameters (`limit = 10`)** are cleaner.

**Hindi Recall:** Function Overloads tab use karte hain jab alag input types par alag exact return type chahiye ho. Simple cases mein optional (`?`) ya default (`= 10`) parameters kaafi hote hain.

### 11. [TG05. keyof, typeof and Indexed Access Types](../TypeScript/Answers/02%20-%20Functions%2C%20Narrowing%20and%20Generics/TG05%20-%20keyof%2C%20typeof%20and%20Indexed%20Access%20Types.md)
- **`keyof T`:** Extracts a union of all property names of a type `T` (e.g., `keyof { id: string; age: number }` -> `"id" | "age"`).
- **`typeof value`:** Extracts the TypeScript type of a runtime JS variable, object, or function.
- **Indexed Access (`T[K]`):** Looks up the type of a specific property on `T` (e.g., `User["email"]` or `User[keyof User]`).

**Hindi Recall:** `keyof` kisi type ki saari keys ka union nikalta hai, `typeof` runtime JS variable se TS type nikalta hai, aur `T["key"]` (Indexed Access) kisi specific property ka type nikalta hai.

### 12. [TG06. Readonly, Tuples and Index Signatures (Record)](../TypeScript/Answers/02%20-%20Functions%2C%20Narrowing%20and%20Generics/TG06%20-%20Readonly%2C%20Tuples%20and%20Index%20Signatures%20(Record).md)
- **`readonly` / `ReadonlyArray<T>`:** Prevents accidental mutation of properties or arrays at compile time (great for React props and Redux state).
- **Tuple (`[string, number]`):** A fixed-length array where each position has a known type (like React's `useState` returning `[state, setState]`).
- **Index Signature (`[key: string]: number`) / `Record<K, V>`:** Used for dictionaries/maps where keys are dynamic at runtime.

**Hindi Recall:** `readonly` compile time par mutation rokta hai, Tuple fixed-length aur position-typed array hota hai (jaise `useState`), aur `Record<K, V>` / Index Signature dynamic key-value objects type karne ke liye use hota hai.

## 03 - Advanced Types and Utilities

### 13. [TA01. Built-in Utility Types (Partial, Required, Pick, Omit, Record)](../TypeScript/Answers/03%20-%20Advanced%20Types%20and%20Utilities/TA01%20-%20Built-in%20Utility%20Types%20(Partial%2C%20Required%2C%20Pick%2C%20Omit%2C%20Record).md)
TypeScript includes built-in **Utility Types** to transform existing types without duplicating code:
- **`Partial<T>`:** Makes all properties optional (great for `PATCH /users/:id` update payloads).
- **`Required<T>`:** Makes all optional properties required.
- **`Pick<T, K>`:** Keeps only the listed keys (e.g., `Pick<User, "id" | "name">`).
- **`Omit<T, K>`:** Removes specific keys (e.g., `Omit<User, "password">` before sending API responses).
- **`Record<K, V>`:** Builds an object type with keys `K` and values `V`.

**Hindi Recall:** `Partial` sab fields optional karta hai (update API ke liye), `Required` sab required, `Pick` sirf selected fields rakhta hai, `Omit` sensitive fields (jaise `password`) hatata hai, aur `Record<K, V>` key-value map banata hai.

### 14. [TA02. ReturnType, Parameters, Awaited, Exclude and Extract](../TypeScript/Answers/03%20-%20Advanced%20Types%20and%20Utilities/TA02%20-%20ReturnType%2C%20Parameters%2C%20Awaited%2C%20Exclude%20and%20Extract.md)
These utility types inspect functions, promises, and unions:
- **`ReturnType<F>`:** Extracts the return type of a function type (useful for Redux `RootState = ReturnType<typeof store.getState>`).
- **`Parameters<F>`:** Extracts a tuple of a function's parameter types.
- **`Awaited<T>`:** Unwraps a `Promise<T>` (even nested promises) to get the resolved value type.
- **`Exclude<U, M>` / `Extract<U, M>`:** Filters members out of or into a **union** type (while `Omit`/`Pick` work on **object** keys).

**Hindi Recall:** `ReturnType` function ka return type, `Parameters` parameters tuple, aur `Awaited` Promise ke andar ka resolved type nikalta hai. `Exclude`/`Extract` unions par kaam karte hain (jabki `Omit`/`Pick` objects par).

### 15. [TA03. Conditional Types and infer Keyword](../TypeScript/Answers/03%20-%20Advanced%20Types%20and%20Utilities/TA03%20-%20Conditional%20Types%20and%20infer%20Keyword.md)
A **Conditional Type** works like a ternary operator at the type level: `T extends U ? X : Y`. When combined with the **`infer`** keyword, you can extract (capture) a type from inside another type—for example, pulling `T` out of `Promise<T>`, `Array<T>`, or a function's return type.

**Hindi Recall:** Conditional Types type-level `if/else` (`T extends U ? X : Y`) hote hain. `infer` keyword kisi wrapper type (jaise `Promise<T>` ya `T[]`) ke andar se inner type extract karne ke liye use hota hai.

### 16. [TA04. Mapped Types and Template Literal Types](../TypeScript/Answers/03%20-%20Advanced%20Types%20and%20Utilities/TA04%20-%20Mapped%20Types%20and%20Template%20Literal%20Types.md)
A **Mapped Type** loops over every key in a union (`[K in keyof T]`) to transform an existing object type—that's how `Partial<T>` and `Readonly<T>` are implemented. **Template Literal Types** build new string literal unions using backticks (`` `on${Capitalize<Event>}` ``), which is great for typing event names, CSS classes, or API routes.

**Hindi Recall:** Mapped Types `keyof T` par loop karke naya object type banate hain (jaise `Partial` ya `Nullable<T>`). Template Literal Types backticks se string unions generate karte hain (jaise `"onClick" | "onHover"`).

### 17. [TA05. Covariance, Contravariance and Structural Typing (Duck Typing)](../TypeScript/Answers/03%20-%20Advanced%20Types%20and%20Utilities/TA05%20-%20Covariance%2C%20Contravariance%20and%20Structural%20Typing%20(Duck%20Typing).md)
TypeScript uses **Structural Typing** ("Duck Typing"): two types are compatible if their **shapes** match, even if their names differ (unlike Java/C# nominal typing). **Covariance** means a subtype is assignable to a supertype (e.g., `Dog[]` can be read as `Animal[]`, or function return types). **Contravariance** applies to **function parameters** under `strictFunctionTypes`: a function expecting a broader parameter (`(a: Animal) => void`) can safely replace one expecting `(d: Dog) => void`, but not the reverse.

**Hindi Recall:** TypeScript **Structural Typing** follow karta hai—naam nahi, object ka shape match hona chahiye. Return types **covariant** hote hain aur function parameters (`strictFunctionTypes` mein) **contravariant** hote hain.

### 18. [TA06. Declaration Files (.d.ts), declare and Module Augmentation](../TypeScript/Answers/03%20-%20Advanced%20Types%20and%20Utilities/TA06%20-%20Declaration%20Files%20(.d.ts)%2C%20declare%20and%20Module%20Augmentation.md)
A **`.d.ts` (Declaration File)** contains only TypeScript type definitions with zero runtime JavaScript—used to give types to plain JS libraries (like `@types/express`). The **`declare`** keyword tells TypeScript *"this global variable or module exists at runtime (e.g., `window.analytics` or `*.css`), trust me."* **Module Augmentation** lets you extend an existing library's types—most famously adding `req.user` to Express's `Request` interface.

**Hindi Recall:** `.d.ts` files mein sirf type definitions hoti hain (JS runtime code nahi). `declare` se global variables/modules batate hain, aur **Module Augmentation** se Express ke `Request` mein `req.user` jaisi custom properties add karte hain.

## 04 - TypeScript in React, Node.js and Production

### 19. [TP01. tsconfig.json Important Options (strict, target, moduleResolution)](../TypeScript/Answers/04%20-%20TypeScript%20in%20React%2C%20Node.js%20and%20Production/TP01%20-%20tsconfig.json%20Important%20Options%20(strict%2C%20target%2C%20moduleResolution).md)
`tsconfig.json` controls how TypeScript type-checks and compiles your project. The most important flag is **`"strict": true`**, which turns on `strictNullChecks`, `noImplicitAny`, and `strictFunctionTypes` together. Other key settings: **`target`** (output JS version like `ES2022`), **`module` & `moduleResolution`** (`NodeNext` for Node.js ESM/CJS, `Bundler` for Next.js/Vite), **`noUncheckedIndexedAccess`** (safer array/object lookups), and **`skipLibCheck: true`** (faster builds).

**Hindi Recall:** `tsconfig.json` mein `"strict": true` sabse zaroori setting hai (`strictNullChecks` + `noImplicitAny` on karta hai). Node.js ke liye `NodeNext` aur Next.js/Vite ke liye `Bundler` moduleResolution use karte hain.

### 20. [TP02. Typing Express.js (Request, Response, Middleware, Error Handler)](../TypeScript/Answers/04%20-%20TypeScript%20in%20React%2C%20Node.js%20and%20Production/TP02%20-%20Typing%20Express.js%20(Request%2C%20Response%2C%20Middleware%2C%20Error%20Handler).md)
In Express.js with TypeScript, import `Request`, `Response`, `NextFunction`, and `ErrorRequestHandler` from `"express"`. You can type route params, query, and body directly via `Request<Params, ResBody, ReqBody, Query>`, or keep it clean by validating `req.body` with **Zod** inside middleware. For custom properties like `req.user` set by JWT auth middleware, use **Module Augmentation** on `express-serve-static-core`.

**Hindi Recall:** Express mein `Request`, `Response`, `NextFunction` aur `ErrorRequestHandler` import karte hain. `req.user` jaisi auth properties ke liye Module Augmentation use karte hain, aur `req.body` validation ke liye Zod best hai.

### 21. [TP03. Typing React Components (Props, Events, useState, useRef, Children)](../TypeScript/Answers/04%20-%20TypeScript%20in%20React%2C%20Node.js%20and%20Production/TP03%20-%20Typing%20React%20Components%20(Props%2C%20Events%2C%20useState%2C%20useRef%2C%20Children).md)
In modern React + TypeScript, type component props with a `type` or `interface` directly on the function parameter (prefer this over `React.FC`). Use **`React.ReactNode`** for `children`, **`React.ChangeEvent<HTMLInputElement>`** / **`React.FormEvent`** for events, explicit generics **`useState<User | null>(null)`** when initial state is `null`, and **`useRef<HTMLInputElement>(null)`** for DOM refs.

**Hindi Recall:** React mein props ke liye `interface`/`type` use karein (`React.FC` avoid karein), `children` ke liye `ReactNode`, DOM refs ke liye `useRef<HTMLInputElement>(null)`, aur native props inherit karne ke liye `ComponentPropsWithoutRef<"button">` use karein.

### 22. [TP04. Runtime Validation with Zod and z.infer (TypeScript + API Safety)](../TypeScript/Answers/04%20-%20TypeScript%20in%20React%2C%20Node.js%20and%20Production/TP04%20-%20Runtime%20Validation%20with%20Zod%20and%20z.infer%20(TypeScript%20%2B%20API%20Safety).md)
TypeScript disappears at runtime—so if an external client sends `{ age: "not-a-number" }` to your Express API, TypeScript alone cannot stop it. **Zod** solves this by validating data at **runtime** and automatically generating the **TypeScript type** from the same schema using **`z.infer<typeof Schema>`**. That gives you a single source of truth for both compile-time types and runtime API/env validation.

**Hindi Recall:** TypeScript runtime par nahi chalta, isliye API `req.body` ya `process.env` validate karne ke liye **Zod** use karte hain. `z.infer<typeof Schema>` se ek hi schema se runtime validation aur TS type dono mil jaate hain.

### 23. [TP05. Common TypeScript Errors and Tricky Interview Questions](../TypeScript/Answers/04%20-%20TypeScript%20in%20React%2C%20Node.js%20and%20Production/TP05%20-%20Common%20TypeScript%20Errors%20and%20Tricky%20Interview%20Questions.md)
Interviewers love asking about classic TypeScript gotchas:
1. **Why is `Object.keys(obj)` typed as `string[]` instead of `(keyof T)[]`?** Because TypeScript uses **structural typing**, so an object at runtime might hold extra properties not listed in the interface.
2. **Why does `catch (err)` type `err` as `unknown`?** Because in JS anyone can `throw "a string"` or `throw null`, not just `Error` instances—so you must check `err instanceof Error` first.
3. **Excess Property Checking:** Assigning a fresh object literal `{ id: 1, extra: 2 }` to `User` fails, while assigning a variable `const x = { id: 1, extra: 2 }; const u: User = x;` succeeds due to structural typing.

**Hindi Recall:** Classic TS interview questions: `Object.keys` structural typing ki wajah se `string[]` deta hai, `catch (err)` mein `err` `unknown` hota hai (kyunki JS mein kuch bhi throw ho sakta hai), aur fresh object literals par excess property check lagta hai.

### 24. [TP06. Migrating a JavaScript Project to TypeScript Step by Step](../TypeScript/Answers/04%20-%20TypeScript%20in%20React%2C%20Node.js%20and%20Production/TP06%20-%20Migrating%20a%20JavaScript%20Project%20to%20TypeScript%20Step%20by%20Step.md)
You should never rewrite an entire production JavaScript codebase to TypeScript in one giant PR. Migrate **incrementally**:
1. Add `tsconfig.json` with **`"allowJs": true`** and `"strict": false` first so existing `.js` files keep running.
2. Rename leaf utility files and shared models/DTOs from `.js` -> `.ts` first (bottom-up).
3. Install `@types/node`, `@types/express`, `@types/react` and add `tsc --noEmit` to CI.
4. Gradually enable strict flags (`noImplicitAny`, `strictNullChecks`, then `"strict": true`) folder by folder.

**Hindi Recall:** JS se TS migration ek saath nahi, **step-by-step** karte hain: pehle `allowJs: true` lagayein, phir bottom-up (`utils -> services -> routes/UI`) `.ts` mein convert karein, aur end mein `"strict": true` on karein.

