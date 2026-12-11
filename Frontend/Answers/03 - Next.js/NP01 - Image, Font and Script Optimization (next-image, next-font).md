# NP01. Image, Font and Script Optimization (next-image, next-font)

**Interview Answer (Simple):**
Next.js includes built-in components that dramatically improve **Core Web Vitals (LCP & CLS)**:
- **`next/image` (`<Image />`):** Automatically resizes images for the user's screen, converts to **WebP/AVIF**, lazy-loads below-the-fold images, and reserves exact `width`/`height` (preventing layout shift / CLS). Use `priority` on the above-the-fold hero image for fast LCP!
- **`next/font`:** Downloads Google Fonts at build time and self-hosts them with zero external Google network requests and zero font-flash / CLS.
- **`next/script`:** Controls when third-party scripts (Google Analytics, Stripe) load (`afterInteractive`, `lazyOnload`).

**Key Points:**
- **External Image Domains:** Whitelist S3/Cloudinary/CDN domains in `next.config.mjs` under `images.remotePatterns`.
- **`fill` Prop:** For unknown aspect ratios, use `fill` with `sizes="..."` inside a `position: relative` container.

**Example:**
```tsx
import Image from "next/image";
import { Inter } from "next/font/google";

const inter = Inter({ subsets: ["latin"] });
// <Image src="/hero.png" alt="Hero" width={1200} height={600} priority />
```

**Hindi Summary:**
`<Image />` automatic WebP/AVIF conversion, lazy loading aur CLS prevention deta hai (hero image par `priority` lagayein). `next/font` Google Fonts ko build time par self-host karke zero layout shift deta hai.
