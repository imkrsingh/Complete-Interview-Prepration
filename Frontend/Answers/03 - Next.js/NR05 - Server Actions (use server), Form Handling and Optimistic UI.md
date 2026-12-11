# NR05. Server Actions (use server), Form Handling and Optimistic UI

**Interview Answer (Simple):**
**Server Actions (`"use server"`)** are async functions that execute securely on the server when triggered by a React `<form action={...}>` or button click—eliminating the need to manually create a `POST /api/...` route and `fetch()` call. Next.js handles the RPC POST request automatically, integrates with **`useActionState`** (loading/error state) and **`useOptimistic`** (instant UI feedback before server confirms), and works even with progressive enhancement.

**Key Points:**
- **Always Validate & Authenticate Inside:** Server Actions are public HTTP endpoints under the hood! Always check `auth()` session and validate `formData` with **Zod** inside every Server Action.
- **Revalidate After Mutation:** Call `revalidatePath()` or `redirect()` after updating the DB so the UI updates automatically.

**Example:**
```tsx
// app/actions.ts
"use server";
import { revalidatePath } from "next/cache";

export async function createTodo(formData: FormData) {
  const title = String(formData.get("title") || "").trim();
  if (!title) return { error: "Title required" };
  await db.todo.create({ data: { title } });
  revalidatePath("/todos");
}
```

**Hindi Summary:**
**Server Actions (`"use server"`)** bina alag API route banaye form submit ya button click par seedha server par DB mutation chalane dete hain. Dhyaan rakhein: har Server Action ke andar Auth aur Zod validation zaroor lagayein!
