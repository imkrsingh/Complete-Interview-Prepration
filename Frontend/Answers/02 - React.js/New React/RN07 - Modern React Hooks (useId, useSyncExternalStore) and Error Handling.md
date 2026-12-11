# RN07. Modern React Hooks (`useId`, `useSyncExternalStore`, `useInsertionEffect`) & Error Handling

**Interview Answer (Simple):**
Alongside React 19 hooks, modern React includes specialized hooks and better root error handling:
1. **`useId()`:** Generates unique, deterministic IDs that match between server (SSR) and client hydration — ideal for `<label htmlFor={id}>` and `<input id={id}>`. Never use it for list `key`s.
2. **`useSyncExternalStore(subscribe, getSnapshot)`:** Safely subscribes to external non-React stores (browser APIs like `navigator.onLine`, Redux, Zustand) without **tearing** in concurrent rendering.
3. **`useInsertionEffect`:** Fires before DOM mutations; meant only for CSS-in-JS libraries to inject `<style>` tags before layout reads.
4. **React 19 Error Handling & Hydration Diffs:** `createRoot` supports `onUncaughtError`, `onCaughtError`, and `onRecoverableError`, plus React 19 prints a clear **single diff** for hydration mismatches instead of multiple vague warnings.

**Example:**
```jsx
function EmailField() {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>Email</label>
      <input id={id} type="email" />
    </>
  );
}
```

**Hindi Summary:**
**`useId()`** SSR aur client hydration ke liye matching unique IDs banata hai (accessibility `htmlFor` ke liye); **`useSyncExternalStore`** external stores (Redux/browser APIs) ko concurrent mode mein safely read karta hai; aur React 19 mein `createRoot` par `onUncaughtError`/`onCaughtError` callbacks aur clean hydration mismatch diffs milte hain.
