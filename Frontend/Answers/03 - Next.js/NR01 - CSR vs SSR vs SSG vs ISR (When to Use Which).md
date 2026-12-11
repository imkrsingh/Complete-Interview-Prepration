# NR01. CSR vs SSR vs SSG vs ISR (When to Use Which)

**Interview Answer (Simple):**
Next.js supports four rendering strategies:
- **CSR (Client-Side Rendering):** The browser renders the page using JavaScript after receiving data from the server. Provides better performance after the initial load (best for private dashboards).
- **SSR (Server-Side Rendering):** The server renders the complete HTML and sends it to the browser on every request. Improves **SEO** and **initial load performance** (triggered by `cookies()`, `headers()`, or `force-dynamic`).
- **SSG (Static Site Generation):** The page is generated at **build time**. Best for **Blogs, Documentation sites, and Marketing pages**.
- **ISR (Incremental Static Regeneration):** Also creates static pages, but allows them to **update automatically after a certain time** without rebuilding the whole app. Best for **E-Commerce product pages and News websites**.

**Key Points:**
- **Next.js 15+ Default:** `fetch()` is uncached by default unless you opt into caching (`{ cache: "force-cache" }` or `next: { revalidate: 60 }`).
- **Hybrid Power:** You can mix SSG for `/pricing`, ISR for `/products/[id]`, and SSR for `/dashboard` in the same app.

**Example:**
```tsx
// ISR: Regenerate this page at most once every 60 seconds
export const revalidate = 60;

export default async function BlogPage() {
  const posts = await db.post.findMany();
  return <PostList posts={posts} />;
}
```

**Hindi Summary:**
**SSG** build time par static HTML banata hai (blogs, docs, marketing pages), **ISR** static pages ko fixed time ke baad bina poora app rebuild kiye update karta hai (e-commerce products, news sites), **SSR** har request par server par HTML render karta hai (better SEO & initial load), aur **CSR** browser mein JS se page render karta hai.
