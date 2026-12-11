# NX02. App Router vs Pages Router (File-Based Routing, Layouts, Templates)

**Interview Answer (Simple):**
**Pages Router** (`pages/about.tsx`) is the older Next.js architecture where every component was client-rendered/hydrated and data fetching used `getServerSideProps` / `getStaticProps`. **App Router** (`app/about/page.tsx`) is the modern React 18/19 architecture built on **React Server Components**, nested **`layout.tsx`** (preserves state across child route changes), **`loading.tsx`**, **`error.tsx`**, and **Streaming SSR**. Note that **`template.tsx`** looks like `layout.tsx`, except it **re-mounts** and resets state on every navigation (great for enter animations or per-page analytics).

**Key Points:**
- **App Router (`app/`):** Only `page.tsx` makes a route publicly accessible (so you can safely co-locate components/helpers in the same folder).
- **Layout vs Template:** `layout.tsx` stays mounted and keeps state; `template.tsx` creates a fresh instance on every route change.
- **Data Fetching:** App Router replaces `getServerSideProps`/`getStaticProps` with simple `async` Server Components.

**Example:**
```text
app/
├── layout.tsx          (Shared Navbar/Footer - stays mounted)
├── dashboard/
│   ├── layout.tsx      (Dashboard Sidebar)
│   ├── loading.tsx     (Auto Suspense fallback)
│   └── page.tsx        (/dashboard)
```

**Hindi Summary:**
Purana **Pages Router** `getServerSideProps` use karta tha, jabki naya **App Router** Server Components, nested `layout.tsx` (state preserve karta hai), `loading.tsx`, aur Streaming par chalta hai. `template.tsx` har navigation par re-mount hota hai.
