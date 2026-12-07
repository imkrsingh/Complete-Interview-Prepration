# DG02. Cycle Detection in Directed and Undirected Graphs

**Interview Answer (Simple):**
Cycle detection differs between undirected and directed graphs:
- **Undirected Graph:** Track `(node, parent)` in DFS (or use Union-Find). If you see a `visited` neighbor that is **not** your immediate `parent`, there is a cycle.
- **Directed Graph:** A single `visited` set isn't enough (a diamond `A -> B -> D`, `A -> C -> D` is NOT a cycle!). Use **3 states** (`0 = unvisited`, `1 = visiting / in current recursion stack`, `2 = done`). Seeing a neighbor in state `1` means a **back-edge (cycle)**!

**Key Points:**
- **Directed Alternative:** **Kahn's BFS Topological Sort**—if processed nodes `< totalNodes`, a cycle exists.
- **Complexity:** **$O(V + E)$ time** and **$O(V)$ space**.

**Example:**
```js
// Directed Cycle Detection (0=unvisited, 1=visiting, 2=visited)
function hasCycleDirected(n, adj) {
  const state = new Uint8Array(n);
  function dfs(u) {
    state[u] = 1;
    for (const v of adj[u]) {
      if (state[v] === 1) return true;
      if (state[v] === 0 && dfs(v)) return true;
    }
    state[u] = 2;
    return false;
  }
  for (let i = 0; i < n; i++) if (state[i] === 0 && dfs(i)) return true;
  return false;
}
```

**Hindi Summary:**
Undirected graph mein `neighbor !== parent` se cycle pakadte hain. Directed graph mein `0 (unvisited), 1 (visiting), 2 (done)` 3-state DFS lagate hain—agar state `1` wale node par pahunchein toh cycle hai.
