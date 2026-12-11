# NA04. Parallel Routes (@slot) and Intercepting Routes (Modal Pattern)

**Interview Answer (Simple):**
Two advanced App Router patterns power modern dashboards and Instagram-style modals:
- **Parallel Routes (`@analytics`, `@team`):** Render **multiple independent pages** simultaneously inside the same `layout.tsx`—each slot gets its own `loading.tsx` and `error.tsx`!
- **Intercepting Routes (`(.)photo/[id]`):** When a user clicks a photo card inside `/feed`, it opens as a **Modal** over `/feed` while changing the URL to `/photo/123`. If the user refreshes the page or shares the URL, Next.js renders the full standalone `/photo/123` page!

**Key Points:**
- **`default.tsx`:** Always add a `default.tsx` inside Parallel Route slots so soft navigations or hard refreshes don't 404 when a slot has no matching sub-route.
- **Intercept Conventions:** `(.)` = same level, `(..)` = one level up, `(...)` = from `app/`.

**Example:**
```text
app/dashboard/
├── layout.tsx          (renders {children}, {analytics}, {revenue})
├── @analytics/page.tsx (independent loading.tsx & error.tsx!)
└── @revenue/page.tsx
```

**Hindi Summary:**
**Parallel Routes (`@slot`)** ek hi layout mein multiple independent sections (alag loading/error states ke saath) dikhate hain. **Intercepting Routes (`(.)`)** Instagram jaisa modal pattern banate hain—click par modal khulta hai, refresh par poora page!
