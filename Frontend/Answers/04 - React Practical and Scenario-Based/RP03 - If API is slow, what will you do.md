# RP03. If API is slow, what will you do?

**Interview Answer (Simple):**
If an API is slow, I improve UX and performance on the frontend using:
1. **Show loading spinner or skeleton loader** so the user gets immediate visual feedback.
2. **Optimize API calls** (avoid unnecessary duplicate calls, use debouncing on search inputs).
3. **Use Pagination** (or infinite scroll) instead of fetching thousands of records at once.
4. **Use Caching** (e.g., React Query / TanStack Query, RTK Query, or browser/memory cache).
5. **Use Lazy Loading** for heavy components and images.

**Example:**
```jsx
if (isLoading) return <SkeletonLoader />;
```

**Hindi Summary:**
Agar API slow ho toh frontend par loading spinner ya skeleton loader dikhate hain, API calls optimize karte hain (debounce/avoid duplicate calls), large data ke liye **Pagination**, repeat calls bachane ke liye **Caching**, aur heavy UI ke liye **Lazy Loading** use karte hain.
