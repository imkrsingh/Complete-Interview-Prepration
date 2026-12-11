# NP04. Hydration Mismatch Errors in Next.js (Causes and Fixes)

**Interview Answer (Simple):**
**Hydration** is when React attaches event listeners to the server-rendered HTML in the browser. A **Hydration Mismatch Error** (*"Text content / Hydration failed because initial UI does not match what was rendered on the server"*) happens when a Client Component renders **different HTML on the server vs the first browser render**.
Common causes: `Date.now()`, `Math.random()`, reading `window` / `localStorage` during render, invalid HTML nesting (`<p>` inside `<p>` or `<div>` inside `<p>`), or browser extensions modifying the DOM.

**Key Points:**
- **Fix 1 (`useEffect`):** Move browser-only checks (`window.innerWidth`, `localStorage`, local timezone formatting) inside `useEffect` so the initial client render matches the server.
- **Fix 2 (`suppressHydrationWarning`):** Use on timestamps/theme attributes where a small server-client difference is expected.
- **Fix 3 (`next/dynamic` with `ssr: false`):** Disable SSR for browser-only widgets (e.g., rich text editors or charts).

**Example:**
```tsx
"use client";
import { useEffect, useState } from "react";

export function ClientClock() {
  const [time, setTime] = useState<string>("");
  useEffect(() => setTime(new Date().toLocaleTimeString()), []);
  return <span>{time || "..."}</span>; // Matches server on 1st render!
}
```

**Hindi Summary:**
Hydration Mismatch tab aata hai jab server HTML aur browser ka pehla render match na kare (jaise `Date.now()`, `Math.random()`, `localStorage` ya `<p>` ke andar `<div>`). Fix karne ke liye browser-only logic `useEffect` mein daalein ya `ssr: false` use karein.
