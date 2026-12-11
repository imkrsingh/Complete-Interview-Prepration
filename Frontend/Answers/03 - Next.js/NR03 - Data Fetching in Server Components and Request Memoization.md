# NR03. Data Fetching in Server Components and Request Memoization

**Interview Answer (Simple):**
In App Router, Server Components are `async` functions—you can `await fetch(...)` or query PostgreSQL/MongoDB directly inside them with zero API route boilerplate. If two components on the same page (like `<Header />` and `<Profile />`) both call the exact same `fetch(url)` during one render pass, Next.js **automatically deduplicates** it via **Request Memoization** so only 1 network request runs. For direct DB/ORM queries (Prisma/Drizzle), wrap the function in React's **`cache()`** to get the same deduplication!

**Key Points:**
- **Avoid Waterfalls:** Use `Promise.all([getUser(), getOrders()])` instead of sequential `await`s when queries are independent.
- **`cache()` for DB Queries:** Request Memoization only auto-applies to `fetch()`; use `import { cache } from "react"` for `db.query()`.
- **Scope:** Request Memoization lasts only for **one single server render pass**, not across different users.

**Example:**
```ts
import { cache } from "react";

export const getCurrentUser = cache(async (id: string) => {
  return db.user.findUnique({ where: { id } });
});
```

**Hindi Summary:**
Server Components `async` hote hain—aap seedha `await fetch()` ya DB query chala sakte hain. Ek hi render mein duplicate `fetch()` calls ko Next.js **Request Memoization** se 1 baar hi chalata hai, aur DB queries ke liye React `cache()` use karte hain.
