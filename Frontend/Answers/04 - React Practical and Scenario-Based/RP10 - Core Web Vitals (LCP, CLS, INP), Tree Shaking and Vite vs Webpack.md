# RP10. Core Web Vitals (LCP, CLS, INP), Tree Shaking and Vite vs Webpack

**Interview Answer (Simple):**
Google measures real-world frontend performance using **Core Web Vitals**:
- **LCP (Largest Contentful Paint < 2.5s):** How fast the main hero image/heading loads (fix with CDN, `priority` image preloading, SSR).
- **CLS (Cumulative Layout Shift < 0.1):** Visual jumping while loading (fix by setting explicit `width`/`height` on images and skeleton placeholders).
- **INP (Interaction to Next Paint < 200ms):** How fast the page responds to clicks/typing (fix with code splitting, `useTransition`, Web Workers).
- **Tree Shaking & Bundlers:** Tree Shaking removes unused ES module exports (`import { map }`). **Vite** uses native ESM in dev (instant startup) + Rollup for prod, making it much faster than legacy **Webpack**.

**Key Points:**
- **Image Optimization:** Use WebP/AVIF, `loading="lazy"` for below-the-fold images, and `next/image` or responsive `srcset`.
- **Bundle Splitting:** Use `React.lazy()` + `Suspense` so heavy charts/editors load only when opened.

**Example:**
```text
LCP (< 2.5s) -> Loading speed (CDN, SSR, preload hero image)
CLS (< 0.1)  -> Layout stability (explicit img width/height, skeletons)
INP (< 200ms)-> Responsiveness (code splitting, debounce, no long JS tasks)
```

**Hindi Summary:**
Core Web Vitals: **LCP** (main content load speed), **CLS** (page jump na ho â€” image width/height set karein), aur **INP** (click/input responsiveness). **Tree Shaking** unused code hatata hai, aur **Vite** native ESM ki wajah se Webpack se bahut fast hai.

