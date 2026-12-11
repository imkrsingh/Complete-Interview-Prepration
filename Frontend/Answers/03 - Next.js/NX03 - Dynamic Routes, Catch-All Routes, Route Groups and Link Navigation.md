# NX03. Dynamic Routes, Catch-All Routes, Route Groups and Link Navigation

**Interview Answer (Simple):**
Next.js App Router uses folder naming conventions for routing:
- **Dynamic Route (`app/blog/[slug]/page.tsx`):** Matches `/blog/hello`, receiving `params.slug`.
- **Catch-All (`[...slug]`):** Matches `/docs/a/b/c`; **Optional Catch-All (`[[...slug]]`)** also matches `/docs`.
- **Route Groups (`(auth)/login/page.tsx`):** Parentheses organize folders or share separate layouts **without** adding `(auth)` to the URL (`/login`).
- **Navigation:** Use `<Link href="/about">` for client-side prefetching & instant transitions, and `useRouter()` (`"use client"`) for programmatic redirects.

**Key Points:**
- **Private Folders (`_components`):** Prefixing a folder with `_` excludes it from routing completely.
- **Prefetching:** `<Link>` automatically prefetches visible routes in production for near-instant page switches.

**Example:**
```tsx
// app/products/[id]/page.tsx (Next.js 15+: params is a Promise)
export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  return <h1>Product #{id}</h1>;
}
```

**Hindi Summary:**
`[slug]` dynamic route banata hai, `[...slug]` catch-all, aur `(group)` folder URL mein dikhe bina routes organize/layout share karne deta hai. Navigation ke liye `<Link>` prefetching deta hai aur `useRouter()` programmatic redirect ke liye use hota hai.
