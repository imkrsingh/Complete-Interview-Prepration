# NR04. Next.js Caching Layers and Revalidation (revalidatePath, revalidateTag)

**Interview Answer (Simple):**
Next.js has 4 caching layers, and knowing how to bust stale cache is a classic interview question:
1. **Request Memoization:** Deduplicates identical `fetch` calls during one render.
2. **Data Cache:** Persistent server cache across requests for `fetch(..., { cache: "force-cache", next: { tags: ["products"] } })`.
3. **Full Route Cache:** Pre-rendered HTML/RSC payload cached on the server at build/ISR time.
4. **Router Cache:** Client-side in-memory cache for visited routes.

When data changes (e.g., inside a Server Action), you trigger **On-Demand Revalidation** using **`revalidatePath("/products")`** (clears a route) or **`revalidateTag("products")`** (clears all fetches tagged `"products"`).

**Key Points:**
- **Next.js 15 Change:** `fetch()` and Route Handlers (`GET`) are **not cached by default** in Next.js 15+ (unlike Next.js 14)—you opt in explicitly with `force-cache` or `revalidate`.
- **Time-Based vs On-Demand:** `next: { revalidate: 3600 }` refreshes every hour; `revalidateTag()` refreshes *immediately* after a mutation.

**Example:**
```ts
// Fetch with tag
await fetch("https://api.example.com/posts", { next: { tags: ["posts"] } });

// Inside Server Action after creating a post:
import { revalidateTag } from "next/cache";
revalidateTag("posts");
```

**Hindi Summary:**
Next.js mein Request Memoization, Data Cache, Full Route Cache aur Router Cache hote hain. Jab data update ho, tab **`revalidatePath()`** ya **`revalidateTag()`** call karke turant fresh data serve karte hain.
