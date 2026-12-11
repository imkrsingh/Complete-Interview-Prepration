# RN05. React Server Components (RSC) & Server Actions (`use client` / `use server`)

**Interview Answer (Simple):**
**React Server Components (RSC)** run **only on the server** and send rendered UI (without their JavaScript bundle) to the client, reducing client bundle size and enabling direct backend/database access. **Server Actions** (`"use server"`) are async functions that run on the server and can be called directly from Client Components or `<form action={...}>`.

**Key Points:**
- **Server Components (default in RSC frameworks like Next.js):** Zero client JS bundle, can `async/await` databases/APIs directly, cannot use `useState`/`useEffect`/event handlers.
- **`"use client"` directive:** Marks the boundary for interactive components that run in the browser and can use hooks/events.
- **`"use server"` directive:** Exposes server functions safely as RPC endpoints for mutations and form submissions.
- **Serialization Rule:** Props passed from Server Components to Client Components must be serializable (no functions, class instances, or DOM nodes).

**Example:**
```jsx
// Server Action (actions.js)
"use server";
export async function createTodo(formData) {
  await db.todo.create({ title: formData.get("title") });
}
```

**Hindi Summary:**
**React Server Components (RSC)** sirf server par run hote hain aur browser mein unka JavaScript bundle nahi jaata (direct DB access possible hota hai). Interactive UI ke liye **`"use client"`** aur server-side form mutations/functions ke liye **`"use server"`** (Server Actions) use hota hai.
