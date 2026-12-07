# DG05. Shortest Path Algorithms (Dijkstra and Bellman-Ford)

**Interview Answer (Simple):**
Pick the shortest path algorithm based on edge weights:
- **Unweighted Graph:** Standard **BFS** ($O(V + E)$).
- **Weighted Graph (Non-negative weights):** **Dijkstra's Algorithm**—greedily pop the closest unvisited node from a **Min-Heap** (`[dist, node]`), relax its outgoing edges (`if (d + w < dist[v])`), and push updates ($O(E \log V)$).
- **Negative Edge Weights (or at most $K$ stops):** **Bellman-Ford**—relax all $E$ edges $V - 1$ times ($O(V \cdot E)$); great for *Cheapest Flights Within K Stops*.

**Key Points:**
- **Why Dijkstra fails on negative edges:** Once a node is popped as "finalized", a later negative edge could make it shorter.
- **Stale Heap Entries:** In JS, if `d > dist[u]`, simply `continue` (lazy deletion).

**Example:**
```text
Unweighted         -> BFS                  O(V + E)
Positive Weights   -> Dijkstra (Min-Heap)  O(E log V)
Negative / K Stops -> Bellman-Ford         O(V * E)
```

**Hindi Summary:**
Unweighted graph mein **BFS**, positive weighted graph mein **Dijkstra (Min-Heap)** ($O(E \log V)$), aur negative weights ya "at most K stops" mein **Bellman-Ford** use karte hain.
