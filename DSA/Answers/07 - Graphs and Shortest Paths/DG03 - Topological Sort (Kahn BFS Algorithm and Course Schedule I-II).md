# DG03. Topological Sort (Kahn BFS Algorithm and Course Schedule I-II)

**Interview Answer (Simple):**
**Topological Sort** orders vertices of a **DAG (Directed Acyclic Graph)** so that for every dependency `u -> v`, `u` appears before `v` (used in build systems, package managers, and Course Schedule).
**Kahn's Algorithm (BFS):**
1. Compute `inDegree[v]` (number of prerequisites) for every node.
2. Push all nodes with `inDegree === 0` into a queue.
3. Pop `u`, append to `order`, decrement `inDegree[v]` for each neighbor `v`; whenever `inDegree[v] === 0`, push `v`.
4. If `order.length === numNodes`, return `order`; otherwise there's a **cycle** (impossible)!

**Key Points:**
- **Course Schedule I:** Return `order.length === numCourses`.
- **Course Schedule II:** Return `order` (or `[]` if cycle).
- **Complexity:** **$O(V + E)$ time** and **$O(V + E)$ space**.

**Example:**
```js
function findOrder(n, prerequisites) {
  const adj = Array.from({ length: n }, () => []);
  const inDeg = new Int32Array(n);
  for (const [course, pre] of prerequisites) {
    adj[pre].push(course);
    inDeg[course]++;
  }
  const q = [], order = [];
  for (let i = 0; i < n; i++) if (inDeg[i] === 0) q.push(i);
  for (let idx = 0; idx < q.length; idx++) {
    const u = q[idx];
    order.push(u);
    for (const v of adj[u]) if (--inDeg[v] === 0) q.push(v);
  }
  return order.length === n ? order : [];
}
```

**Hindi Summary:**
Dependencies / prerequisites wale questions mein **Kahn's Topological Sort (BFS)** lagate hain: `inDegree === 0` wale nodes queue mein daal kar step-by-step process karte hain; agar `order.length < n` toh cycle hai.
