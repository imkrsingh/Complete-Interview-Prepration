# TG04. Function Overloads and Optional or Default Parameters

**Interview Answer (Simple):**
**Function Overloads** let one function accept different combinations of argument types and return a different, exact return type for each—without writing multiple separate functions. You declare one or more **overload signatures** above a single **implementation signature** (which is hidden from callers). For simpler cases, **optional parameters (`name?: string`)** or **default parameters (`limit = 10`)** are cleaner.

**Key Points:**
- **Implementation Signature Rule:** The implementation signature must be compatible with all overloads, and callers can only invoke the overload signatures above it.
- **Overloads vs Unions:** Use overloads when the **return type depends on the input type**; otherwise a simple union parameter is cleaner.

**Example:**
```ts
function parseId(id: string): string;
function parseId(id: number): number;
function parseId(id: string | number): string | number {
  return typeof id === "string" ? id.trim() : id;
}
```

**Hindi Summary:**
Function Overloads tab use karte hain jab alag input types par alag exact return type chahiye ho. Simple cases mein optional (`?`) ya default (`= 10`) parameters kaafi hote hain.
