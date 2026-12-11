# NP05. Deploying Next.js (Vercel vs Docker Self-Hosting Standalone Output)

**Interview Answer (Simple):**
You can deploy Next.js in three main ways depending on your infrastructure:
1. **Vercel (Zero-Config):** Built by the Next.js team—automatically handles SSR, ISR caching, Image Optimization, Edge Middleware, and preview deployments per PR.
2. **Docker / AWS ECS / Azure ACA (Self-Hosted):** Set **`output: "standalone"`** in `next.config.mjs`—Next.js bundles only the minimal `server.js` and required `node_modules`, shrinking your Docker image from 1GB+ down to **~120MB**!
3. **Static Export (`output: "export"`):** Generates pure HTML/CSS/JS (`out/`) for S3 + CloudFront or GitHub Pages (only when you don't use SSR, Middleware, or Server Actions).

**Key Points:**
- **Multi-Instance ISR Note:** When self-hosting multiple Next.js containers behind a Load Balancer, configure a shared **Redis cache handler** so ISR revalidation stays consistent across containers.
- **Multi-Stage Dockerfile:** Build in stage 1 (`npm run build`), copy `.next/standalone`, `.next/static`, and `public/` into stage 2 (`node:20-alpine` non-root).

**Example:**
```js
// next.config.mjs for Docker production
const nextConfig = {
  output: "standalone",
};
export default nextConfig;
```

**Hindi Summary:**
Vercel par Next.js zero-config chalta hai. Docker/AWS/Azure par deploy karne ke liye `next.config.mjs` mein **`output: "standalone"`** lagayein (image size ~120MB ho jaati hai), aur pure static sites ke liye `output: "export"` use karein.
