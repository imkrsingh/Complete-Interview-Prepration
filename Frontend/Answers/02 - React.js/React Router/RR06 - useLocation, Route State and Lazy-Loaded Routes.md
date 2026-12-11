# RR06. `useLocation`, Route State & Lazy-Loaded Routes

**Interview Answer (Simple):**
- **`useLocation()`:** Returns the current location object (`pathname`, `search`, `hash`, `state`), useful for analytics, checking current path, or reading state passed via `<Link state={...}>` / `navigate(path, { state })`.
- **Lazy-Loaded Routes:** Combine `React.lazy()` and `<Suspense>` on `<Route>` elements so page bundles load only when the user visits that route.

**Example:**
```jsx
const AdminPanel = React.lazy(() => import("./AdminPanel"));

<Suspense fallback={<Spinner />}>
  <Routes>
    <Route path="/admin" element={<AdminPanel />} />
  </Routes>
</Suspense>
```

**Hindi Summary:**
**`useLocation()`** current URL ki details (`pathname`, `search`, `state`) deta hai, aur **`React.lazy()` + `<Suspense>`** se route-level code splitting hoti hai taaki heavy pages sirf visit karne par hi load hon.
