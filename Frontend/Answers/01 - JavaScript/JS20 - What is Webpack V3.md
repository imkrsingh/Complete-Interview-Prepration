# JS20. What is Webpack?

**Interview Answer (Simple):**
**Webpack** is a tool that bundles all frontend assets like JS, CSS, and images into optimized files for production.

**Key Points:**
- Uses **Loaders** (to transform CSS/SCSS/TS/JSX into JS) and **Plugins** (to minify, split chunks, and generate `index.html`).
- Supports **Code Splitting** and **Tree Shaking** (removing unused code) for faster page loads.
- Modern tools like **Vite** are faster in development, while Webpack is still widely used in enterprise React apps.

**Example:**
```text
src/ (index.js, App.jsx, styles.css, logo.png)
  └──[Webpack Bundle]──> dist/ (bundle.min.js, styles.min.css)
```

**Hindi Summary:**
Webpack ek module bundler tool hai jo saare frontend assets (JS, CSS, images) ko production ke liye optimized files mein bundle karta hai.
