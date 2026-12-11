# RR01. `BrowserRouter` vs `HashRouter` vs `MemoryRouter`

**Interview Answer (Simple):**
- **`BrowserRouter`:** Uses the HTML5 History API (`pushState`) for clean URLs like `example.com/profile`. Requires server fallback (`index.html`) for unknown paths on page refresh.
- **`HashRouter`:** Uses the URL hash (`example.com/#/profile`). The part after `#` is never sent to the server, so it works on static hosts without server config (worse for SEO).
- **`MemoryRouter`:** Keeps history in memory (no browser URL bar change) — mainly used in **unit tests** and React Native.

**Example:**
```jsx
import { BrowserRouter } from "react-router-dom";

<BrowserRouter>
  <App />
</BrowserRouter>
```

**Hindi Summary:**
**`BrowserRouter`** clean URLs (`/profile`) deta hai (History API se, production mein server fallback chahiye); **`HashRouter`** `#` wale URLs (`/#/profile`) use karta hai (static hosting par bina config chalta hai); aur **`MemoryRouter`** URL bar change kiye bina memory mein routing rakhta hai (testing ke liye).
