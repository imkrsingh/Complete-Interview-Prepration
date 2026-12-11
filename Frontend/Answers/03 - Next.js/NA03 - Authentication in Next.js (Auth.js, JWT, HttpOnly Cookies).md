# NA03. Authentication in Next.js (Auth.js, JWT, HttpOnly Cookies)

**Interview Answer (Simple):**
In Next.js, store authentication tokens in **`HttpOnly`, `Secure`, `SameSite=Lax` cookies** (never `localStorage`, because Server Components and Middleware cannot read `localStorage` and `localStorage` is vulnerable to XSS!). You can either use **Auth.js (NextAuth)** / **Clerk** for OAuth (Google/GitHub) + Credentials, or connect to your custom Node.js/Express auth backend by forwarding/setting `HttpOnly` cookies via `cookies()` from `next/headers`.

**Key Points:**
- **Why Cookies over `localStorage`?** Server Components & `middleware.ts` run on the server and automatically receive cookies on every request!
- **Read-Only in Server Components:** You can *read* `await cookies()` in Server Components, but you can only *set/delete* cookies inside Route Handlers or Server Actions.
- **Data Access Layer (DAL):** Create a cached `getSession()` helper and check authorization right before every DB query.

**Example:**
```ts
import { cookies } from "next/headers";

export async function getAuthUser() {
  const token = (await cookies()).get("accessToken")?.value;
  return token ? verifyJwt(token) : null;
}
```

**Hindi Summary:**
Next.js mein auth ke liye `localStorage` nahi, balki **`HttpOnly` Cookies** use karte hain kyunki Server Components aur Middleware sirf cookies read kar sakte hain (aur XSS se bhi safe rehta hai). OAuth ke liye **Auth.js (NextAuth)** ya Clerk popular hain.
