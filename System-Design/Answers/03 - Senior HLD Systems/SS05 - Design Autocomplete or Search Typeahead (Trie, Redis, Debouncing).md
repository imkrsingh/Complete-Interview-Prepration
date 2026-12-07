# SS05. Design Autocomplete or Search Typeahead (Trie, Redis, Debouncing)

**Interview Answer (Simple):**
Search Autocomplete (like Google or Amazon search bar) must return the **Top 5–10 suggestions** in **< 50ms** on every keystroke.
1. **Frontend Optimization:** Use **Debouncing** (150–250ms) and local browser caching so typing `"iphone"` doesn't fire 6 redundant API calls.
2. **Data Structure (Trie + Pre-computed Top-K):** Store popular search prefixes in an in-memory **Trie** (or **Redis Sorted Sets** per prefix) where each prefix node **already caches its Top-10 most searched queries**—making prefix lookup `O(L)` (length of prefix, ~1ms) instead of scanning millions of child nodes!
3. **Offline Updates:** Log searches to Kafka -> Spark/cron job aggregates hourly/daily counts and rebuilds the Trie/Redis snapshots asynchronously.

**Key Points:**
- **Pre-compute Top-K at Each Node:** Never traverse the entire subtree at query time.
- **Multi-word & Typo Tolerance:** For full-text/fuzzy search, use **Elasticsearch / OpenSearch** (`edge_ngram` + fuzziness).
- **Browser Caching:** Return `Cache-Control: public, max-age=3600` for common prefixes like `"iph"` so CDN/browser serves them instantly.

**Example:**
```text
Trie Node "iph" -> cachedTop5: ["iphone 16", "iphone 15", "iphone case", ...]
User types "iph" (debounced 200ms) -> CDN/Redis -> O(3) lookup -> 5ms response!
```

**Hindi Summary:**
Autocomplete ko <50ms rakhne ke liye frontend par **Debouncing** lagate hain aur backend par **Trie / Redis** ke har prefix node par **Top-10 suggestions pre-compute** karke cache kar dete hain (search counts Kafka se offline update hote hain).
