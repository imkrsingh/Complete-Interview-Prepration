# DT01. Binary Tree Traversals (DFS Pre, In, Post and BFS Level Order)

**Interview Answer (Simple):**
There are two core ways to traverse a Binary Tree (**$O(n)$ time**):
- **DFS (Depth-First Search — Recursion or Stack):**
  - **Preorder (`Root -> Left -> Right`):** Great for cloning/serializing a tree.
  - **Inorder (`Left -> Root -> Right`):** Gives **sorted order** on a Binary Search Tree (BST)!
  - **Postorder (`Left -> Right -> Root`):** Great for deleting a tree or computing bottom-up heights.
- **BFS (Level Order — Queue):** Process nodes level by level using `const len = queue.length` per level.

**Key Points:**
- **Complexity:** Time $O(n)$, Space $O(h)$ for DFS ($h$ = height, worst $O(n)$ skewed) and $O(w)$ for BFS ($w$ = max width, up to $n/2$).
- **JS Queue Note:** In tight $O(n)$ BFS, use an index pointer `i++` instead of `queue.shift()` (which is $O(n)$).

**Example:**
```js
function levelOrder(root) {
  if (!root) return [];
  const res = [], q = [root];
  let idx = 0;
  while (idx < q.length) {
    const size = q.length - idx, level = [];
    for (let i = 0; i < size; i++) {
      const node = q[idx++];
      level.push(node.val);
      if (node.left) q.push(node.left);
      if (node.right) q.push(node.right);
    }
    res.push(level);
  }
  return res;
}
```

**Hindi Summary:**
DFS mein Preorder (`Root-L-R`), Inorder (`L-Root-R` — BST mein sorted deta hai), aur Postorder (`L-R-Root`) hote hain. BFS (Level Order) Queue se level-by-level chalta hai ($O(n)$).
