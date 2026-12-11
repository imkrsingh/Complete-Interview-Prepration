# NX01. What is Next.js and Why Use It Over Plain React (CRA or Vite)

**Interview Answer (Simple):**
Plain **React (Vite)** is a UI library that runs **Client-Side Rendering (CSR)**—the browser downloads an empty HTML shell + JS bundle and then fetches data, which hurts **SEO** and initial **LCP** speed. **Next.js** is a full-stack React framework that adds **Server-Side Rendering (SSR), Static Generation (SSG), Server Components, file-based routing, built-in API Route Handlers/Server Actions, and automatic image/font/code-splitting optimizations** out of the box.

**Key Points:**
- **SEO & Fast Initial Load:** HTML is pre-rendered on the server, so search engines and users see content immediately.
- **Full-Stack Capability:** Write backend endpoints (`route.ts`) and mutations (`Server Actions`) right alongside your React UI.
- **Zero-Config Production Optimizations:** Automatic route-based code splitting, `next/image`, `next/font`, and built-in caching.
- **When Plain React (Vite) is Enough:** Private internal admin dashboards behind login where SEO and initial public load speed don't matter.

**Example:**
```text
React (Vite): Empty <div id="root"> -> Download JS -> Fetch API -> Render
Next.js:      Server renders HTML with data -> Instant First Paint -> Hydrate
```

**Hindi Summary:**
Plain React sirf Client-Side Rendering deta hai jisse SEO aur initial load slow ho sakta hai. **Next.js** React ke upar full-stack framework hai jo **SSR/SSG, Server Components, File Routing, APIs aur Image/SEO optimization** built-in deta hai.
