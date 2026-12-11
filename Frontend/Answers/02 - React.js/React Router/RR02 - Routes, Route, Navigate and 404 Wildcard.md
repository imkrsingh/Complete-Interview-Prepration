# RR02. `Routes`, `Route`, `Navigate` & `404` Wildcard Route

**Interview Answer (Simple):**
- **`<Routes>`:** Replaces v5 `<Switch>` and automatically picks the **best matching** `<Route>` (order doesn't matter like v5).
- **`<Route path="..." element={<Component />} />`:** Maps a URL path to a React element.
- **`<Navigate to="/login" replace />`:** Declarative redirect component (`replace` overwrites the current history entry so Back button doesn't loop).
- **404 Page (`path="*"`):** Catches any unmatched URL.

**Example:**
```jsx
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/old" element={<Navigate to="/new" replace />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

**Hindi Summary:**
React Router v6+ mein `<Routes>` best matching `<Route>` select karta hai, `<Navigate replace />` declarative redirect karta hai, aur `path="*"` se **404 Not Found** page handle hota hai.
