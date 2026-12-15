# PP21. DSA in Python (Binary Search, Sliding Window, BFS-DFS, Trees and DP)

**Interview Answer (Simple):**
Solving Data Structures & Algorithms (DSA) in Python relies on recognizing five core patterns and pairing them with Python's built-in tools (`collections.deque`, `bisect`, `functools.lru_cache`, and `heapq`). **Binary Search** cuts sorted or monotonic search spaces in `O(log n)`, **Sliding Window** handles contiguous subarrays/substrings in `O(n)`, **BFS/DFS** traverses graphs and grids using `deque` or recursion, **Trees** use recursive/iterative traversals for hierarchical data, and **Dynamic Programming (DP)** turns exponential overlapping subproblems into polynomial time via memoization or tabulation.

**Key Points:**
- **Binary Search (`O(log n)`):** Works on sorted arrays *and* monotonic answer spaces ("minimum capacity", "koko eating bananas"). Watch loop bounds (`left <= right` vs `left < right`) and avoid overflow/infinite loops.
- **Sliding Window (`O(n)`):** Maintain a `[left, right]` window and expand `right`; shrink `left` while the window constraint is violated (fixed-size or variable-size).
- **BFS vs DFS:** Use **BFS** (`collections.deque`) for shortest path in unweighted graphs and level-order tree traversal; use **DFS** (recursion or stack) for connected components, cycle detection, and backtracking.
- **Trees:** Most tree problems decompose into returning a value from left/right subtrees (`postorder`) or passing state down (`preorder`); watch Python's recursion limit (`sys.setrecursionlimit`) on skewed trees.
- **Dynamic Programming (DP):** Identify state, transition, and base case. Use `@lru_cache(maxsize=None)` for clean top-down memoization or a bottom-up `dp` array/table to optimize space.

**Example:**
```python
from collections import deque
from functools import lru_cache

# 1. Binary Search (first index >= target)
def lower_bound(nums: list[int], target: int) -> int:
    left, right = 0, len(nums)
    while left < right:
        mid = (left + right) // 2
        if nums[mid] < target:
            left = mid + 1
        else:
            right = mid
    return left

# 2. Sliding Window (longest substring without repeating characters)
def length_of_longest_substring(s: str) -> int:
    seen: dict[str, int] = {}
    left = best = 0
    for right, ch in enumerate(s):
        if ch in seen and seen[ch] >= left:
            left = seen[ch] + 1
        seen[ch] = right
        best = max(best, right - left + 1)
    return best

# 3. BFS on Graph (shortest path in unweighted graph)
def shortest_path(graph: dict[str, list[str]], start: str, goal: str) -> int:
    queue = deque([(start, 0)])
    visited = {start}
    while queue:
        node, dist = queue.popleft()
        if node == goal:
            return dist
        for nxt in graph.get(node, []):
            if nxt not in visited:
                visited.add(nxt)
                queue.append((nxt, dist + 1))
    return -1

# 4. Tree Traversal (max depth of binary tree)
class TreeNode:
    def __init__(self, val: int, left=None, right=None):
        self.val, self.left, self.right = val, left, right

def max_depth(root: TreeNode | None) -> int:
    if not root:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))

# 5. Dynamic Programming (House Robber - O(n) time, O(1) space)
def rob(nums: list[int]) -> int:
    prev2 = prev1 = 0
    for n in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + n)
    return prev1

print("lower_bound:", lower_bound([1, 3, 5, 7], 4))
print("longest_unique:", length_of_longest_substring("abcabcbb"))
print("bfs_dist:", shortest_path({"A": ["B", "C"], "B": ["D"], "C": ["D"]}, "A", "D"))
print("tree_depth:", max_depth(TreeNode(1, TreeNode(2, TreeNode(4)), TreeNode(3))))
print("dp_rob:", rob([2, 7, 9, 3, 1]))
# Output:
# lower_bound: 2
# longest_unique: 3
# bfs_dist: 2
# tree_depth: 3
# dp_rob: 12
```

**Hindi Summary:**
Python mein DSA interviews crack karne ke liye 5 core patterns master karna zaroori hai: sorted ya monotonic search ke liye **Binary Search**, contiguous subarray/substring ke liye **Sliding Window**, shortest path aur graph traversal ke liye **BFS (`deque`) / DFS**, hierarchical problems ke liye **Trees**, aur overlapping subproblems ko fast karne ke liye **Dynamic Programming (`@lru_cache` ya bottom-up table)**.
