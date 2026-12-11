# NA02. Next.js Middleware (Auth Redirects, A-B Testing, Rate Limiting)

**Interview Answer (Simple):**
**`middleware.ts`** (placed at the root or `src/`) runs **before** a request completes—allowing you to redirect unauthenticated users, rewrite URLs for A/B testing or multi-tenancy (`subdomain.app.com`), add security headers, or run lightweight rate limiting. Use `export const config = { matcher: [...] }` so Middleware only runs on protected paths (skipping `_next/static`, images, and favicon).

**Key Points:**
- **Keep Middleware Fast & Lightweight:** Do **not** run heavy database queries (like Prisma/Mongoose) inside Edge Middleware! Only verify JWT cookies (`jose`) or redirect.
- **Defense in Depth:** Always re-verify auth inside Server Components / Server Actions / Route Handlers too—never rely *only* on Middleware.

**Example:**
```ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(req: NextRequest) {
  const token = req.cookies.get("session")?.value;
  if (!token) return NextResponse.redirect(new URL("/login", req.url));
  return NextResponse.next();
}

export const config = { matcher: ["/dashboard/:path*"] };
```

**Hindi Summary:**
`middleware.ts` request poori hone se pehle chalta hai—auth redirects, multi-tenant rewrites, aur headers ke liye use hota hai. Ismein heavy DB calls nahi karte, sirf fast cookie/JWT check karte hain aur `matcher` zaroor lagate hain.
