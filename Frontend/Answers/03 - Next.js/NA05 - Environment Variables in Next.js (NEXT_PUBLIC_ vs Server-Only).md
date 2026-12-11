# NA05. Environment Variables in Next.js (NEXT_PUBLIC_ vs Server-Only)

**Interview Answer (Simple):**
In Next.js, environment variables in `.env.local` are **server-only by default**—meaning `process.env.DATABASE_URL` or `OPENAI_API_KEY` is completely hidden from the browser. Only variables prefixed with **`NEXT_PUBLIC_`** (like `NEXT_PUBLIC_API_URL`) are inlined into the client JavaScript bundle at build time. Never put secret keys under `NEXT_PUBLIC_`, and use the **`server-only`** package to prevent accidental imports of DB/secret modules inside `"use client"` files.

**Key Points:**
- **Build-Time Inlining:** `NEXT_PUBLIC_*` values are baked into JS during `next build`—changing them after build requires rebuilding (or fetching runtime config from server).
- **`server-only` Guard:** `import "server-only";` at the top of `lib/db.ts` causes a build error if anyone imports it in a Client Component.

**Example:**
```env
DATABASE_URL=postgres://...          # Server-only (Safe!)
OPENAI_API_KEY=sk-...                # Server-only (Safe!)
NEXT_PUBLIC_APP_URL=https://app.com  # Exposed to browser JS
```

**Hindi Summary:**
Next.js mein normal env vars sirf server par rehte hain. Jo variable **`NEXT_PUBLIC_`** se start hota hai wahi browser JS bundle mein jaata hai—isliye kabhi DB ya AI secret keys par `NEXT_PUBLIC_` na lagayein!
