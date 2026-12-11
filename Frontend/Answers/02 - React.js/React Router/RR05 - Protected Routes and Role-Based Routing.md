# RR05. Protected Routes & Role-Based Routing in React Router

**Interview Answer (Simple):**
Create a wrapper route component that checks authentication (and optionally user role). If authenticated, render `<Outlet />` (or `children`); otherwise redirect using `<Navigate to="/login" state={{ from: location }} replace />`.

**Example:**
```jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";

function ProtectedRoute({ allowedRoles }) {
  const { user } = useAuth();
  const location = useLocation();

  if (!user) return <Navigate to="/login" state={{ from: location }} replace />;
  if (allowedRoles && !allowedRoles.includes(user.role)) return <Navigate to="/unauthorized" replace />;
  return <Outlet />;
}
```

**Hindi Summary:**
Protected routes mein ek wrapper component check karta hai ki user logged-in hai aur uska role valid hai ya nahi — agar nahi toh `<Navigate to="/login" replace />` se redirect kar deta hai, warna `<Outlet />` render karta hai.
