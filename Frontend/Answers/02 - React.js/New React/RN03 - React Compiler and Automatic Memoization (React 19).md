# RN03. React Compiler and Automatic Memoization (React 19)

**Interview Answer (Simple):**
The **React Compiler** is an opt-in build-time compiler introduced for React 19 that **automatically memoizes** components, values, and callbacks so developers don't have to manually wrap everything in `useMemo`, `useCallback`, and `React.memo`.

**Key Points:**
- **How it works:** Analyzes your React components at build time and caches fine-grained UI/value results when dependencies haven't changed.
- **What it reduces:** Eliminates most manual `useMemo`, `useCallback`, and `React.memo` boilerplate.
- **Rules of React required:** Components must be pure (no mutating props/state directly, hooks called unconditionally at top level) so the compiler can optimize safely.
- **Backward compatible:** Existing `useMemo`/`useCallback` code continues to work; you can adopt the compiler gradually.

**Example:**
```jsx
// Before React Compiler: needed React.memo + useCallback + useMemo
// With React Compiler: plain clean code is automatically memoized!
function ProductList({ products, onSelect }) {
  const active = products.filter((p) => p.inStock);
  return active.map((p) => (
    <ProductRow key={p.id} product={p} onSelect={onSelect} />
  ));
}
```

**Hindi Summary:**
**React Compiler** ek build-time tool hai jo React 19 mein components aur values ko **automatically memoize** kar deta hai. Isse baar-baar manually `useMemo`, `useCallback`, aur `React.memo` lagane ki zaroorat kam ho jaati hai, bas code ko **Rules of React** follow karna hota hai (pure components, no direct mutation).
