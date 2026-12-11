# NA01. Route Handlers (route.ts) vs Server Actions

**Interview Answer (Simple):**
In Next.js App Router, both **Route Handlers** and **Server Actions** run backend code, but they solve different problems:
- **Server Actions (`"use server"`):** Best for **form submissions and UI mutations** called directly from your Next.js React components (supports `revalidatePath`, progressive enhancement, and `useActionState`).
- **Route Handlers (`app/api/.../route.ts`):** Standard REST endpoints (`GET`, `POST`, `PUT`, `DELETE`)—required for **Stripe/Razorpay webhooks**, **mobile apps / external clients**, **OAuth callbacks**, and **SSE streaming** (`GET /api/chat/stream`).

**Key Points:**
- **Cannot live in the same folder as `page.tsx`:** Put `route.ts` inside `app/api/...` so it never conflicts with `page.tsx`.
- **Sequential Queue Note:** Server Actions from the same client are queued sequentially in some cases; use `GET` Route Handlers for parallel data fetching or public JSON APIs.

**Example:**
```ts
// app/api/health/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({ status: "ok", timestamp: Date.now() });
}
```

**Hindi Summary:**
Apne Next.js UI se form submit ya data mutate karne ke liye **Server Actions** best hain. Lekin external webhooks (Stripe), mobile app APIs, OAuth callbacks, ya SSE streaming ke liye **Route Handlers (`route.ts`)** banate hain.
