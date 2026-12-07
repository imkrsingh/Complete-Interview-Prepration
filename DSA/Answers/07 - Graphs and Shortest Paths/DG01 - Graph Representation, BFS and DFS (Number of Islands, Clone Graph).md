# DG01. Graph Representation, BFS and DFS (Number of Islands, Clone Graph)

**Interview Answer (Simple):**
Graphs are represented using an **Adjacency List** (`Map<node, neighbors[]>` — $O(V + E)$ space, best for sparse graphs) or a 2D **Grid**. Always track a **`visited` Set** to avoid infinite loops!
- **Number of Islands (Grid DFS/BFS):** Scan every cell; when you find `'1'`, increment `islands++` and sink the entire connected island (`grid[r][c] = '0'`) via 4-directional DFS/BFS.
- **Clone Graph:** Use a `Map<originalNode, clonedNode>` during DFS/BFS so shared neighbors point to the exact same cloned instance.

**Key Points:**
- **BFS vs DFS:** Use **BFS** (Queue) for **shortest path in unweighted graphs/grids** (e.g., *Rotting Oranges*, *Word Ladder*); use **DFS** for connected components, islands, and cycle checks.
- **Multi-Source BFS:** Push *all* starting cells (e.g., all rotten oranges) into the queue at time `0` before starting BFS!

**Example:**
```js
function numIslands(grid) {
  let count = 0;
  const R = grid.length, C = grid[0].length;
  function dfs(r, c) {
    if (r < 0 || c < 0 || r >= R || c >= C || grid[r][c] !== "1") return;
    grid[r][c] = "0";
    dfs(r + 1, c); dfs(r - 1, c); dfs(r, c + 1); dfs(r, c - 1);
  }
  for (let r = 0; r < R; r++)
    for (let c = 0; c < C; c++)
      if (grid[r][c] === "1") { count++; dfs(r, c); }
  return count;
}
```

**Hindi Summary:**
Graphs ke liye Adjacency List + `visited` Set use karte hain ($O(V + E)$). Unweighted shortest path ke liye **BFS** aur connected components / Number of Islands ke liye **DFS/BFS** chalate hain.
