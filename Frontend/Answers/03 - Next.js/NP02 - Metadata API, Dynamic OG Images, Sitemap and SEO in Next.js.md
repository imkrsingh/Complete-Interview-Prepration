# NP02. Metadata API, Dynamic OG Images, Sitemap and SEO in Next.js

**Interview Answer (Simple):**
Next.js App Router replaces the old `<Head>` component with the **Metadata API**:
- **Static Metadata:** Export `export const metadata: Metadata = { title: "...", description: "..." }` in `layout.tsx` or `page.tsx`.
- **Dynamic Metadata (`generateMetadata`):** Async function in dynamic routes (`/blog/[slug]`) that fetches the post title/description from DB for SEO and social previews.
- **Built-in SEO Files:** Drop `sitemap.ts` and `robots.ts` in `app/` to auto-generate `/sitemap.xml` and `/robots.txt`, and `opengraph-image.tsx` (`ImageResponse`) to generate dynamic social share cards!

**Key Points:**
- **Deduplication:** If `generateMetadata` and `Page` both call the same `fetch()`, Request Memoization ensures it runs only once!
- **Title Template:** Use `title: { template: "%s | MyApp", default: "MyApp" }` in root `layout.tsx`.

**Example:**
```ts
export async function generateMetadata({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPost(slug);
  return { title: post.title, description: post.excerpt };
}
```

**Hindi Summary:**
App Router mein `<Head>` ki jagah static `metadata` object ya dynamic `generateMetadata()` export karte hain. `sitemap.ts`, `robots.ts` aur `opengraph-image.tsx` se complete SEO built-in milta hai.
