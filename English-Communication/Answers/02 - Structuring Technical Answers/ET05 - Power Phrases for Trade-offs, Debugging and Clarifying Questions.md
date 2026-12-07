# ET05. Power Phrases for Trade-offs, Debugging and Clarifying Questions

**Interview Answer (Simple):**
Having a few crisp **engineering phrases** ready makes your communication sound immediately structured and experienced:
- **Clarifying:** `"Just to make sure I'm on the right track, are we assuming...?"`
- **Trade-offs:** `"The upside of this approach is X, though the trade-off is Y."`
- **Debugging:** `"To isolate the root cause, the first thing I'd check is..."`
- **Scaling:** `"This works well up to X requests, and beyond that we can introduce..."`
- **Wrapping up:** `"In short, it comes down to balancing latency against consistency."`

**Key Points:**
- **Use Action Verbs:** *Implemented, Optimized, Reduced, Isolated, Migrated, Automated, Designed*.
- **Quantify Impact:** Instead of *"I made the API fast"*, say *"I reduced API latency from 800ms to 120ms using Redis caching and indexing."*

**Example:**
```text
Weak:   "I fixed the slow database query."
Strong: "To isolate the slow endpoint, I ran EXPLAIN ANALYZE, added a composite index, and dropped p95 latency by 70%."
```

**Hindi Summary:**
*"The trade-off is..."*, *"To isolate the root cause..."*, aur *"I reduced latency from X to Y"* jaise short engineering phrases aapke answer ko turant senior-level bana dete hain.
