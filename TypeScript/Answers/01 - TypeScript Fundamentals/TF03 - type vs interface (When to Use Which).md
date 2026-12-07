# TF03. type vs interface (When to Use Which)

**Interview Answer (Simple):**
Both `type` and `interface` define the shape of objects in TypeScript, and for most object shapes they behave identically. The key differences:
- **`interface`** supports **Declaration Merging** (defining the same interface name twice merges them—used by Express/library types) and uses `extends` for inheritance.
- **`type`** (Type Alias) is more flexible—it can represent **Unions (`string | number`)**, **Primitives**, **Tuples**, and **Mapped/Conditional types**, which `interface` cannot.

**Key Points:**
- **Use `interface`:** For public library APIs, OOP classes (`implements`), or when you need Declaration Merging (e.g., augmenting Express `Request`).
- **Use `type`:** For Union types, React Props, Utility types (`Pick`, `Omit`), and function signatures.
- **Consistency:** Pick one convention per team for object shapes; `type` is slightly more versatile in modern React/TS apps.

**Example:**
```ts
interface User { id: string; }
interface User { name: string; } // Merged: { id: string; name: string }

type Status = "pending" | "paid" | "failed"; // Only `type` can do unions
```

**Hindi Summary:**
`interface` object shapes aur Declaration Merging (`extends`) ke liye best hai. `type` zyada flexible hai kyunki woh Unions (`|`), Tuples aur Mapped types bhi bana sakta hai.
