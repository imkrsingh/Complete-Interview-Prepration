# DL05. LRU Cache Design (Map + Doubly Linked List in O(1))

**Interview Answer (Simple):**
An **LRU (Least Recently Used) Cache** must support `get(key)` and `put(key, val)` in **$O(1)$ time**, evicting the oldest unused key when capacity is full.
- **Classic Data Structure:** **HashMap (`key -> node`)** for $O(1)$ lookup + **Doubly Linked List** (`head` = LRU, `tail` = MRU) for $O(1)$ move-to-front and eviction.
- **JavaScript Shortcut (Interview Bonus!):** JavaScript's built-in **`Map`** preserves insertion order in $O(1)$! Calling `map.delete(key); map.set(key, val)` moves a key to Most Recently Used, and `map.keys().next().value` gives the Least Recently Used key in $O(1)$.

**Key Points:**
- **Know Both:** Explain **HashMap + Doubly Linked List** conceptually (interviewers expect this!), and mention JS `Map` preserves insertion order.
- **Complexity:** `get()` and `put()` are both **$O(1)$ time**, **$O(\text{capacity})$ space**.

**Example:**
```js
class LRUCache {
  constructor(capacity) {
    this.cap = capacity;
    this.map = new Map();
  }
  get(key) {
    if (!this.map.has(key)) return -1;
    const val = this.map.get(key);
    this.map.delete(key);
    this.map.set(key, val); // mark most recently used
    return val;
  }
  put(key, val) {
    if (this.map.has(key)) this.map.delete(key);
    this.map.set(key, val);
    if (this.map.size > this.cap) {
      this.map.delete(this.map.keys().next().value); // evict LRU
    }
  }
}
```

**Hindi Summary:**
LRU Cache $O(1)$ mein karne ke liye **HashMap + Doubly Linked List** use karte hain. JavaScript mein built-in `Map` insertion order maintain karta hai, isliye `delete + set` se bhi clean $O(1)$ LRU ban jaata hai.
