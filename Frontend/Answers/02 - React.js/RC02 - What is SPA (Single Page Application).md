# RC02. What is SPA (Single Page Application)?

**Interview Answer (Simple):**
**SPA (Single Page Application)** is a web app that loads a single HTML page and updates the content dynamically without page reload.

**Key Points:**
- Uses client-side routing (`React Router`) to swap components smoothly without full browser refreshes.
- Fetches data asynchronously via APIs (JSON) instead of requesting full HTML pages on every click.
- **Trade-off:** Fast transitions after initial load, though plain SPAs need SSR/Next.js for strong SEO.

**Example:**
```jsx
// Navigation happens dynamically without reloading index.html
<Link to="/dashboard">Go to Dashboard</Link>
```

**Hindi Summary:**
SPA ek aisi web app hai jo sirf ek HTML page load karti hai aur bina page reload kiye JavaScript se content dynamically update karti hai (jaise Gmail, React apps).
