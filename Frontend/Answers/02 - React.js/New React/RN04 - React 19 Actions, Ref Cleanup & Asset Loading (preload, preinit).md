# RN04. React 19 Actions, Ref Cleanup & Asset Loading (`preload`, `preinit`)

**Interview Answer (Simple):**
Beyond new hooks, React 19 upgrades how async transitions, refs, and assets work:
1. **Async Actions in `useTransition`:** `startTransition(async () => { ... })` now supports `async` functions directly and tracks `isPending` automatically until the async work finishes.
2. **Ref Cleanup Functions:** `ref` callbacks can return a cleanup function that runs when the element unmounts (just like `useEffect` cleanup).
3. **Resource Preloading APIs (`react-dom`):** Built-in helpers like `preload`, `preinit`, `prefetchDNS`, and `preconnect` let React load fonts, stylesheets, and scripts early for faster rendering.
4. **Stylesheet & Async Script Support:** React 19 deduplicates async `<script>` tags and manages `<link rel="stylesheet" precedence="...">` ordering automatically.

**Example:**
```jsx
// 1. Ref cleanup function in React 19
<input
  ref={(el) => {
    el?.focus();
    return () => {
      console.log("Input unmounted / ref cleaned up");
    };
  }}
/>
```

**Hindi Summary:**
React 19 mein `useTransition` ab seedha `async` functions support karta hai (`isPending` automatic track hota hai), `ref` callback se cleanup function return kar sakte hain, aur `react-dom` ke `preload` / `preinit` APIs se fonts, CSS aur scripts ko pehle load karke performance fast bana sakte hain.
