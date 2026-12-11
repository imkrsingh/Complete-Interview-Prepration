# NP03. Edge Runtime vs Node.js Runtime in Next.js

**Interview Answer (Simple):**
Next.js supports two server runtimes (`export const runtime = "nodejs" | "edge"`):
- **Node.js Runtime (Default):** Full access to all Node.js APIs (`fs`, `crypto`, `child_process`), Prisma/Mongoose/PostgreSQL drivers, and npm packages.
- **Edge Runtime:** Lightweight V8-based runtime (Web Standard APIs only: `fetch`, `Request`, `Response`, `crypto.subtle`) that runs globally close to users with **near-zero cold starts**—used by `middleware.ts` by default, though Node.js middleware is also supported in newer Next.js versions.

**Key Points:**
- **Edge Limitations:** Cannot use `fs`, native C++ bindings, or traditional TCP database pools (`pg`, `mongoose`)—requires HTTP-based DBs (Neon/Turso/Upstash Redis) if used on the Edge.
- **When to use Node.js Runtime:** 95% of routes and Server Components talking to PostgreSQL, MongoDB, or Redis.

**Example:**
```ts
export const runtime = "nodejs"; // Default: full npm & DB driver support
// export const runtime = "edge"; // Ultra-fast global V8 (no fs/TCP pools)
```

**Hindi Summary:**
**Node.js Runtime** (default) mein saare npm packages, `fs`, aur PostgreSQL/MongoDB drivers chalte hain. **Edge Runtime** ultra-fast global V8 hai (zero cold start), lekin usmein sirf Web APIs chalti hain (`fs` ya normal DB pools nahi).
