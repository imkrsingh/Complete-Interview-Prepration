# NR02. Streaming SSR and React Suspense in Next.js

**Interview Answer (Simple):**
In traditional SSR, if one slow API call (like `getRecommendations()`) takes 4 seconds, the **entire page** is blocked and the user sees a blank screen for 4 seconds. **Streaming SSR** breaks the HTML into chunks: Next.js immediately streams the fast shell (Navbar + Product Info) to the browser, while slow parts wrapped in **`<Suspense fallback={<Skeleton />}>`** stream in seamlessly as soon as their server data resolves—without blocking the rest of the page!

**Key Points:**
- **Faster TTFB & LCP:** Users see and interact with the main page immediately instead of waiting for the slowest DB query.
- **Zero Extra Client Fetches:** Data still fetches securely on the server—just streamed progressively over the initial HTTP response.
- **Parallel Data Fetching:** Start promises together (`Promise.all`) or wrap independent slow widgets in separate `<Suspense>` boundaries.

**Example:**
```tsx
import { Suspense } from "react";

export default function ProductPage() {
  return (
    <>
      <ProductHeader /> {/* Streams immediately */}
      <Suspense fallback={<ReviewsSkeleton />}>
        <SlowReviews /> {/* Streams in once DB query finishes */}
      </Suspense>
    </>
  );
}
```

**Hindi Summary:**
Normal SSR mein ek slow DB query poori page load ko rok deti hai. **Streaming SSR + `<Suspense>`** se fast part turant browser par stream ho jaata hai aur slow widget ready hone par baad mein fill hota hai.
