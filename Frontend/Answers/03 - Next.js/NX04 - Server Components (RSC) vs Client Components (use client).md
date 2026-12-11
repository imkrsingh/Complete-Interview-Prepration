# NX04. Server Components (RSC) vs Client Components (use client)

**Interview Answer (Simple):**
In App Router, every component is a **Server Component** by default—it executes **only on the server**, can `await` databases or read secrets directly, and ships **zero component JavaScript** to the browser. Add **`"use client"`** at the top of a file only when you need interactivity (`useState`, `useEffect`, `onClick`) or browser APIs (`window`, `localStorage`). Note that Client Components are still pre-rendered to HTML on the server for initial load, then hydrated in the browser!

**Key Points:**
- **Composition Pattern:** Keep pages as Server Components and push `"use client"` down to small leaf components (like `<LikeButton />`).
- **Passing Server inside Client:** You **cannot** `import` a Server Component inside a `"use client"` file, but you **can** pass a Server Component as `children` prop to a Client wrapper!

**Example:**
```tsx
// ServerPage.tsx (No "use client" -> runs on server)
import ClientModal from "./ClientModal";
import ServerDetails from "./ServerDetails";

export default function Page() {
  return <ClientModal><ServerDetails /></ClientModal>; // Valid!
}
```

**Hindi Summary:**
App Router mein components default **Server Components** hote hain (0 JS bundle, direct DB access). Sirf interactivity (`useState`/`onClick`) ya browser APIs ke liye `"use client"` lagate hain—aur Server Component ko Client wrapper ke `children` ke roop mein pass kar sakte hain.
