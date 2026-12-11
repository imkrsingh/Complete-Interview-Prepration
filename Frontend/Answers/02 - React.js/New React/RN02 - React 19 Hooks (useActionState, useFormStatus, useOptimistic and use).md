# RN02. React 19 Hooks (`useActionState`, `useFormStatus`, `useOptimistic` & `use()`)

**Interview Answer (Simple):**
React 19 introduced new hooks/APIs specifically designed for **forms, async actions, optimistic UI, and reading resources**:

1. **`useActionState(fn, initialState)`:**
   - Manages form/action state automatically and returns `[state, formAction, isPending]`.
   - Replaces manual `loading`, `error`, and `data` state boilerplate for form submissions.
2. **`useFormStatus()`** (from `react-dom`):
   - Lets a child component (like a `<SubmitButton />`) read the `pending` status of its parent `<form>` without prop drilling.
3. **`useOptimistic(state, updateFn)`:**
   - Shows an **optimistic (instant) UI update** while an async request is in flight, and automatically reverts if the request fails.
4. **`use(resource)` API:**
   - Reads a **Promise** (integrating with `<Suspense>`) or **Context** — and unlike normal hooks, `use()` can be called **conditionally** inside `if` blocks or loops.

**Example:**
```jsx
import { useActionState } from "react";
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Saving..." : "Save"}</button>;
}

function ProfileForm({ saveName }) {
  const [error, submitAction, isPending] = useActionState(async (prev, formData) => {
    const res = await saveName(formData.get("name"));
    return res.error || null;
  }, null);

  return (
    <form action={submitAction}>
      <input name="name" disabled={isPending} required />
      <SubmitButton />
      {error && <p>{error}</p>}
    </form>
  );
}
```

**Hindi Summary:**
React 19 ke 4 main hooks/APIs: **`useActionState`** form submission ka `state` aur `isPending` handle karta hai; **`useFormStatus`** child button ko parent `<form>` ka `pending` status deta hai; **`useOptimistic`** API complete hone se pehle instant UI update dikhata hai; aur **`use()`** Promise (Suspense ke saath) ya Context ko conditionally bhi read kar sakta hai.
