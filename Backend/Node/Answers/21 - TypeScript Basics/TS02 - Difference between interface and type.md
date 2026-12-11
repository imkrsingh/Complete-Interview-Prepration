# TS2. What is the difference between interface and type?

**Interview Answer (Simple):**
Both `interface` and `type` let you describe the shape of objects and functions in TypeScript.
An `interface` is mainly built for object shapes and classes, and you can declare the same interface twice to merge its fields.
A `type` alias is more flexible—it can represent objects, unions (`string | number`), primitives, and tuples.
In practice, teams often use `interface` for object models and `type` for unions or utility combinations.

**Key Points:**
- **Declaration merging:** `interface` supports merging if declared multiple times; `type` throws a duplicate error.
- **Flexibility:** `type` can define unions, intersections, primitives, and tuples; `interface` only defines object/function shapes.
- **Extending:** `interface` uses `extends`; `type` uses intersections (`&`).
- Both are removed at compile time and have zero runtime cost.

**Example:**
```ts
interface User { id: number; name: string; }
interface User { role: string; } // Merges with above

type ID = string | number; // Union (only possible with type)
type Admin = User & { permissions: string[] };
```

**Hindi Summary:**
`interface` aur `type` dono data ka structure define karne ke kaam aate hain.
`interface` mainly objects ke liye hota hai aur declaration merging support karta hai, jabki `type` zyada flexible hai (unions, primitives sab bana sakta hai).
Aam taur par objects ke liye `interface` aur unions ya complex types ke liye `type` use karte hain.
