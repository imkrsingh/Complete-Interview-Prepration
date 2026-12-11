# RC21. What is React Router, Link vs <a> and useNavigate?

**Interview Answer (Simple):**
**React Router** handles client-side routing in React SPAs.
- **`Link` vs `<a>`:** `Link` is used for client-side navigation in React **without page reload**, while the `<a>` tag reloads the entire page.
- **Why use `Link` instead of `<a>` in React?** `Link` enables instant client-side navigation without refreshing the page (preserving React state and avoiding re-downloading JS/CSS).
- **`useNavigate()`:** Programmatic navigation hook (e.g., redirect to `/dashboard` after login).

**Example:**
```jsx
import { Link, useNavigate } from "react-router-dom";

function Navbar() {
  const navigate = useNavigate();
  return (
    <nav>
      <Link to="/profile">Profile</Link>
      <button onClick={() => navigate("/dashboard")}>Go</button>
    </nav>
  );
}
```

**Hindi Summary:**
React mein `<a>` tag poora page reload karta hai, jabki `<Link>` bina page refresh kiye client-side navigation karta hai. Code ke andar redirect karne ke liye `useNavigate()` hook use karte hain.
