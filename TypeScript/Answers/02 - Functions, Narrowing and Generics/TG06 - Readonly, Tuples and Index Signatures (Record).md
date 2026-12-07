# TG06. Readonly, Tuples and Index Signatures (Record)

**Interview Answer (Simple):**
- **`readonly` / `ReadonlyArray<T>`:** Prevents accidental mutation of properties or arrays at compile time (great for React props and Redux state).
- **Tuple (`[string, number]`):** A fixed-length array where each position has a known type (like React's `useState` returning `[state, setState]`).
- **Index Signature (`[key: string]: number`) / `Record<K, V>`:** Used for dictionaries/maps where keys are dynamic at runtime.

**Key Points:**
- **`readonly` is compile-time only:** It doesn't freeze objects at runtime like `Object.freeze()`.
- **`noUncheckedIndexedAccess`:** Turning this on in `tsconfig.json` makes `dict["missing"]` return `Value | undefined` instead of blindly assuming it exists!

**Example:**
```ts
type UserEntry = [id: number, name: string]; // Labeled Tuple
const scores: Record<string, number> = { alice: 95, bob: 88 };

interface Config {
  readonly apiUrl: string;
}
```

**Hindi Summary:**
`readonly` compile time par mutation rokta hai, Tuple fixed-length aur position-typed array hota hai (jaise `useState`), aur `Record<K, V>` / Index Signature dynamic key-value objects type karne ke liye use hota hai.
