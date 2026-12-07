# DX03. Segment Tree and Fenwick Tree (Range Queries and Point Updates)

**Interview Answer (Simple):**
When an array changes frequently (**Point Updates**) AND you need fast **Range Queries** (`sum(L..R)`, `min(L..R)`), Prefix Sums fail ($O(n)$ per update).
- **Segment Tree:** A binary tree over array intervals (`4 * n` array) supporting **any** associative range query (`sum`, `min`, `max`, `gcd`) and point/range updates (with Lazy Propagation) in **$O(\log n)$**.
- **Fenwick Tree (Binary Indexed Tree — BIT):** A super compact `n + 1` array using `i & -i` (lowest set bit) for **Range Sum** and **Point Update** in **$O(\log n)$** with half the code of a Segment Tree.

**Key Points:**
- **BIT vs Segment Tree:** Use **Fenwick Tree** for Range Sum + Point Update (10 lines of code); use **Segment Tree** for Range Min/Max or Range Updates.
- **Complexity:** Build $O(n)$, Query $O(\log n)$, Update $O(\log n)$.

**Example:**
```js
// Fenwick Tree (1-indexed)
class BIT {
  constructor(n) { this.tree = new Int32Array(n + 1); }
  add(i, delta) {
    for (; i < this.tree.length; i += i & -i) this.tree[i] += delta;
  }
  prefixSum(i) {
    let s = 0;
    for (; i > 0; i -= i & -i) s += this.tree[i];
    return s;
  }
  rangeSum(l, r) { return this.prefixSum(r) - this.prefixSum(l - 1); }
}
```

**Hindi Summary:**
Jab array update bhi ho aur fast range sum/min/max bhi chahiye ho, tab **Segment Tree** ya **Fenwick Tree (BIT)** use karte hain—dono query aur update **$O(\log n)$** mein karte hain.
