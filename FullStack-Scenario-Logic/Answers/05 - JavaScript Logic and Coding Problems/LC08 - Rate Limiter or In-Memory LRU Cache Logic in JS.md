# LC8. Rate Limiter or In-Memory LRU Cache Logic in JS

**Interview Answer (Simple):**
In JavaScript, `Map` preserves insertion order, which makes building an `O(1)` LRU Cache very clean. On `get(key)`, if the key exists, I delete it and re-insert it so it moves to the most-recently-used end. On `put(key, val)`, I update or insert the key, and if `map.size > capacity`, I evict the oldest item using `map.keys().next().value`.

**Key Points:**
- `Map` maintains insertion order: first key is Least Recently Used (LRU), last is newest.
- Delete + re-set on `get` and `put` refreshes a key's position in `O(1)` time.
- Evict the oldest entry with `this.cache.delete(this.cache.keys().next().value)`.

**Example:**
```js
class LRUCache {
  constructor(cap) { this.cap = cap; this.cache = new Map(); }
  get(key) {
    if (!this.cache.has(key)) return -1;
    const val = this.cache.get(key);
    this.cache.delete(key); this.cache.set(key, val);
    return val;
  }
  put(key, val) {
    if (this.cache.has(key)) this.cache.delete(key);
    this.cache.set(key, val);
    if (this.cache.size > this.cap) this.cache.delete(this.cache.keys().next().value);
  }
}
const lru = new LRUCache(2);
lru.put("a", 1); lru.put("b", 2); lru.get("a"); lru.put("c", 3);
console.log(lru.get("b"), lru.get("a")); // -1 1
```

**Hindi Summary:**
JS ka `Map` insertion order yaad rakhta hai, isliye `O(1)` LRU Cache banana aasan hai. Jab bhi koi key access ya update ho, use delete karke dubara set karo; capacity full hone par `Map` ka pehla key delete kar do.
