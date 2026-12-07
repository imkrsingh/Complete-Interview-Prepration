# DG04. Union-Find (Disjoint Set Union - Path Compression and Rank)

**Interview Answer (Simple):**
**Union-Find (DSU)** tracks dynamic connected components in **$O(\alpha(n)) \approx O(1)$** amortized time per operation—supporting `find(x)` (get root representative) and `union(x, y)` (merge two groups). Two optimizations make it practically $O(1)$:
1. **Path Compression:** Inside `find(x)`, flatten the tree by setting `parent[x] = find(parent[x])`.
2. **Union by Rank / Size:** Always attach the smaller tree under the larger tree's root.

**Key Points:**
- **Classic Uses:** *Number of Connected Components*, *Redundant Connection* (first edge where `find(u) === find(v)` forms a cycle!), *Accounts Merge*, and *Kruskal's MST*.
- **Complexity:** Nearly **$O(1)$** per `find`/`union`.

**Example:**
```js
class DSU {
  constructor(n) {
    this.p = Array.from({ length: n }, (_, i) => i);
    this.rank = new Int32Array(n);
  }
  find(x) {
    return this.p[x] === x ? x : (this.p[x] = this.find(this.p[x]));
  }
  union(a, b) {
    let ra = this.find(a), rb = this.find(b);
    if (ra === rb) return false; // already connected (cycle!)
    if (this.rank[ra] < this.rank[rb]) [ra, rb] = [rb, ra];
    this.p[rb] = ra;
    if (this.rank[ra] === this.rank[rb]) this.rank[ra]++;
    return true;
  }
}
```

**Hindi Summary:**
Union-Find (DSU) connected components aur cycle check ko **Path Compression + Union by Rank** ki madad se lagbhag **$O(1)$** mein karta hai.
