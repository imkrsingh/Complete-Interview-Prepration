# RP08. What is Hydration in React and State Hydration?

**Interview Answer (Simple):**
**Hydration in React** is the process where client-side React attaches event listeners and internal state to static HTML already rendered by the server (SSR), making the page interactive without re-creating the DOM from scratch. **State Hydration** is the related step of restoring pre-fetched server state (serialized JSON embedded in the HTML) into the client-side store (like Redux, Zustand, or React Query) so the client matches the server's initial data without refetching.

**Key Points:**
- **DOM Hydration:** `hydrateRoot()` connects React's Virtual DOM and event handlers to server-rendered HTML.
- **State Hydration:** Rehydrating client state from `window.__INITIAL_STATE__` or Next.js/TanStack Query dehydrated state.
- **Hydration Mismatch:** Occurs when the server HTML differs from the client's first render (e.g., using `Date.now()` or `window` during render).
- Improves First Contentful Paint (FCP) and SEO while keeping full SPA interactivity.

**Example:**
```jsx
// Client entry hydrating server-rendered HTML
import { hydrateRoot } from "react-dom/client";
import App from "./App";

const initialState = window.__INITIAL_STATE__;
hydrateRoot(document.getElementById("root"), <App initialState={initialState} />);
```

**Hindi Summary:**
React Hydration wo process hai jisme server se aayi static HTML ke upar client-side React event listeners aur interactivity attach karta hai, bina poora DOM dubara banaye. State Hydration ka matlab hai server par fetch kiye gaye data ko client ke store (jaise Redux ya React Query) mein load karna taaki client aur server ka initial data match kare.
