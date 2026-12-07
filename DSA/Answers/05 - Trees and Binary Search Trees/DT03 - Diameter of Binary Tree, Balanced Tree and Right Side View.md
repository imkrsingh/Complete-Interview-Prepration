# DT03. Diameter of Binary Tree, Balanced Tree and Right Side View

**Interview Answer (Simple):**
- **Diameter of Binary Tree:** Longest path between any two nodes (may not pass through root!). At each node, `leftHeight + rightHeight` is a candidate diameter, while DFS returns `1 + Math.max(leftH, rightH)` to the parent—solving in **$O(n)$** (not $O(n^2)$).
- **Balanced Binary Tree:** Return `-1` immediately if `Math.abs(leftH - rightH) > 1` or a subtree already returned `-1`.
- **Right Side View:** Run BFS Level Order and push the **last** node of each level (`i === size - 1`).

**Key Points:**
- **Bottom-Up $O(n)$ Trick:** Never call a separate `height()` inside `diameter()` (that makes it $O(n^2)$)—compute height and update `best` in one post-order DFS!

**Example:**
```js
function diameterOfBinaryTree(root) {
  let best = 0;
  function height(node) {
    if (!node) return 0;
    const l = height(node.left), r = height(node.right);
    best = Math.max(best, l + r);
    return 1 + Math.max(l, r);
  }
  height(root);
  return best;
}
```

**Hindi Summary:**
Diameter aur Balanced Tree ko $O(n)$ mein karne ke liye ek hi bottom-up DFS mein height return karte hain aur `left + right` se max diameter update karte hain. Right Side View BFS level order ke har level ka last node hota hai.
