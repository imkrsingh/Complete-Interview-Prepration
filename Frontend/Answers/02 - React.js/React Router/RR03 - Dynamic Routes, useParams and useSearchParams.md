# RR03. Dynamic Routes (`:id`), `useParams` & `useSearchParams`

**Interview Answer (Simple):**
- **Dynamic Routes (`:id`):** Define URL path parameters like `/users/:id` to render detail pages dynamically.
- **`useParams()`:** Hook that extracts route parameters (`const { id } = useParams()`).
- **`useSearchParams()`:** Hook that reads and updates URL query strings (`?page=2&sort=asc`), working like `useState` synced with the URL.

**Example:**
```jsx
// Route: <Route path="/products/:id" element={<ProductDetail />} />
import { useParams, useSearchParams } from "react-router-dom";

function ProductDetail() {
  const { id } = useParams();
  const [searchParams, setSearchParams] = useSearchParams();
  const tab = searchParams.get("tab") || "info";

  return <button onClick={() => setSearchParams({ tab: "reviews" })}>{id} - {tab}</button>;
}
```

**Hindi Summary:**
Dynamic URL parameters (`/users/:id`) ko read karne ke liye **`useParams()`** use hota hai, aur query strings (`?page=2`) ko read/update karne ke liye **`useSearchParams()`** use karte hain.
