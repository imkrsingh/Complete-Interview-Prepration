# 🧠 DSA Pattern Recognition Cheat Sheet ("Kaunsa Pattern Kab Lagana Hai?")

Use this 30-second guide in coding interviews to pick the right data structure & algorithm immediately:

| Clue in the Problem Statement | Pattern to Use | Time Complexity |
| :--- | :--- | :---: |
| **"Find pair/count/anagram" in unsorted array** | **HashMap / Set** (`DA02`, `DA03`) | $O(n)$ |
| **"Sorted array" + find pair / 3Sum / remove duplicates** | **Two Pointers** (`DS01`, `DS02`) | $O(n)$ |
| **"Contiguous subarray / substring" + longest/shortest/sum** | **Sliding Window** (`DS03`–`DS05`) | $O(n)$ |
| **"Next greater/smaller element" or matching brackets** | **Monotonic Stack / Stack** (`DL01`, `DL02`) | $O(n)$ |
| **"Sorted / Rotated array" or "Find min/max feasible value"** | **Binary Search** (`DB01`–`DB03`) | $O(\log n)$ |
| **"Cycle in Linked List" or "Find middle"** | **Fast & Slow Pointers** (`DL04`) | $O(n)$ |
| **"O(1) get and put with eviction"** | **LRU Cache (Map + DLL)** (`DL05`) | $O(1)$ |
| **"Generate all subsets / permutations / combinations"** | **Backtracking** (`DB04`, `DB05`) | $O(2^n)$ / $O(n!)$ |
| **"Tree depth / path / BST / level-by-level"** | **Tree DFS / BFS** (`DT01`–`DT05`) | $O(n)$ |
| **"Top K / Kth largest / Merge K sorted / Median stream"** | **Heap (Priority Queue)** (`DH01`–`DH04`) | $O(n \log k)$ |
| **"Prefix matching / Autocomplete / Word dictionary"** | **Trie** (`DH05`) | $O(L)$ |
| **"Grid islands / Connected components / Shortest unweighted"** | **Graph BFS / DFS / Union-Find** (`DG01`, `DG04`) | $O(V + E)$ |
| **"Course prerequisites / Build order / Dependencies"** | **Topological Sort** (`DG03`) | $O(V + E)$ |
| **"Weighted shortest path (non-negative edges)"** | **Dijkstra's Algorithm** (`DG05`) | $O(E \log V)$ |
| **"Count ways / Min cost / Max profit with overlapping choices"** | **Dynamic Programming** (`DP01`–`DP04`) | $O(n)$ / $O(n \cdot m)$ |
| **"Intervals / Reach end / Locally optimal choice works"** | **Greedy / Sort Intervals** (`DA05`, `DP05`) | $O(n \log n)$ |
