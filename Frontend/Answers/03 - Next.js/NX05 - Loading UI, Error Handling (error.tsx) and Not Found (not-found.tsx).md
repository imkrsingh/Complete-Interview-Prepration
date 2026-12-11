# NX05. Loading UI, Error Handling (error.tsx) and Not Found (not-found.tsx)

**Interview Answer (Simple):**
App Router provides special file conventions for resilient UX:
- **`loading.tsx`:** Automatically wraps `page.tsx` in a React `<Suspense>` boundary, showing an instant skeleton UI while server data loads.
- **`error.tsx`:** Must be a **`"use client"`** component! It wraps the route segment in an Error Boundary, receives `{ error, reset }`, and lets users retry (`reset()`) without crashing the whole app or parent layout.
- **`not-found.tsx`:** Triggered automatically for unknown URLs or manually by calling `notFound()` when a DB record doesn't exist.

**Key Points:**
- **Root Error Boundary (`global-error.tsx`):** Catches errors in the root `app/layout.tsx` itself (must include `<html>` and `<body>`).
- **Granular Isolation:** Placing `error.tsx` inside `/dashboard` keeps your top Navbar working even if `/dashboard` crashes.

**Example:**
```tsx
"use client";
export default function Error({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <div>
      <p>Failed to load: {error.message}</p>
      <button onClick={() => reset()}>Try Again</button>
    </div>
  );
}
```

**Hindi Summary:**
`loading.tsx` automatic Suspense skeleton dikhata hai, `error.tsx` (`"use client"`) route crash hone par `reset()` retry button deta hai, aur `not-found.tsx` 404 UI handle karta hai.
