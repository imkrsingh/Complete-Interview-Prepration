# RC14. What is Lazy Loading?

**Interview Answer (Simple):**
**Lazy loading** is a technique where data or components are loaded only when they are needed, not at the initial load.

**Use Cases:**
- To load heavy components (charts, modals, admin dashboards via `React.lazy` + `Suspense`)
- To load images (`<img loading="lazy" />`)

**Example:**
```jsx
import { lazy, Suspense } from "react";

const AdminPanel = lazy(() => import("./AdminPanel"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <AdminPanel />
    </Suspense>
  );
}
```

**Hindi Summary:**
Lazy Loading mein heavy components ya images ko shuru mein load karne ke bajay tabhi load karte hain jab unki zaroorat hoti hai—jisse initial page load fast ho jaata hai.
