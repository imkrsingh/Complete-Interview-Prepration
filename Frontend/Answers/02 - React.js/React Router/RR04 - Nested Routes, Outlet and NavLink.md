# RR04. Nested Routes, `<Outlet />` & `NavLink` Active Styling

**Interview Answer (Simple):**
- **Nested Routes & `<Outlet />`:** Let parent routes render shared layouts (Navbar, Sidebar) and place `<Outlet />` where the matched child route renders.
- **`NavLink` vs `Link`:** `NavLink` is a special `<Link>` that knows whether it is **active** (`isActive`), making it easy to highlight the current navigation tab.

**Example:**
```jsx
function DashboardLayout() {
  return (
    <div>
      <NavLink to="/dashboard/stats" className={({ isActive }) => (isActive ? "active" : "")}>
        Stats
      </NavLink>
      <Outlet /> {/* Child route renders here */}
    </div>
  );
}
```

**Hindi Summary:**
**Nested Routes** mein parent layout (Sidebar/Navbar) ke andar **`<Outlet />`** lagate hain jahan child routes render hote hain. **`NavLink`** automatically `isActive` state deta hai jisse active menu link highlight kar sakte hain.
