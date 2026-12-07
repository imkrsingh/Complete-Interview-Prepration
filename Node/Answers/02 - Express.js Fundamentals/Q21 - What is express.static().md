# Q21. What is express.static()?

**Interview Answer (Simple):**
`express.static()` is a built-in Express middleware that serves static files—like images, CSS, client-side JavaScript, or PDFs—directly from a folder.
Instead of writing a separate route for every single image or stylesheet, you just pass your folder name (like `'public'`) to `express.static()`.
Every file inside that folder then becomes directly available in the browser by its path.

**Key Points:**
- Built right into Express—you don't need to install any extra package.
- Supports adding a URL prefix, like `app.use('/files', express.static('uploads'))`.
- Only expose a dedicated folder (like `public`), never your project root, so `.env` and code stay safe.
- Automatically handles browser caching headers and ignores hidden files (dotfiles) by default.

**Example:**
```js
// Serves public/logo.png at http://localhost:3000/logo.png
app.use(express.static('public'));
```

**Hindi Summary:**
`express.static()` Express ka built-in middleware hai jo ek folder (jaise `public`) se images, CSS aur JS files ko seedhe serve kar deta hai.
Isse har file ke liye alag route nahi likhna padta, bas dhyan rakhein ki sirf dedicated folder serve karein, poora project root nahi.
