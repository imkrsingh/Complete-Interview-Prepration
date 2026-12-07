# FS06. User sees blank screen or stale React build after new deployment

**Interview Answer (Simple):**
This happens because the user's browser has cached the old `index.html`, which points to old hashed JS chunk files (`main.abc123.js`) that no longer exist on the server after the new deploy. When the browser tries to load the missing JS file, the server returns 404 or HTML, causing a blank white screen. To fix it, never cache `index.html` (`Cache-Control: no-cache`), while keeping long-term caching on hashed assets, and add an Error Boundary to auto-reload on chunk errors.

**Key Points:**
- Set `Cache-Control: no-cache, no-store, must-revalidate` for `index.html` on CDN/Nginx.
- Keep `Cache-Control: public, max-age=31536000, immutable` for `/assets/*.js` and `.css` (they have content hashes).
- Wrap lazy-loaded routes in a React Error Boundary that catches `ChunkLoadError` and calls `window.location.reload()`.
- Optionally poll a `/version.json` endpoint or show a "New version available, click to refresh" toast.

**Example:**
```nginx
location = /index.html {
  add_header Cache-Control "no-cache, no-store, must-revalidate";
}
location /assets/ {
  add_header Cache-Control "public, max-age=31536000, immutable";
}
```

**Hindi Summary:**
Naye deploy ke baad agar browser purana `index.html` cache kar le, toh wo purani JS files dhundhta hai jo delete ho chuki hain aur blank screen aati hai.
Fix karne ke liye `index.html` par `no-cache` lagao aur chunk load fail hone par Error Boundary se page reload kara do.
