# DT02. Max Depth, Invert Tree, Same Tree and Subtree of Another Tree

**Interview Answer (Simple):**
These four tree classics use clean **post-order / recursive DFS** ($O(n)$):
- **Max Depth:** `if (!root) return 0; return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));`
- **Invert Binary Tree:** Swap `root.left` and `root.right` recursively.
- **Same Tree (`p, q`):** If both `null` -> `true`; if one `null` or `p.val !== q.val` -> `false`; recurse `(p.left, q.left) && (p.right, q.right)`.
- **Subtree of Another Tree:** For each node in `root`, check `isSameTree(root, subRoot) || isSubtree(root.left, subRoot) || isSubtree(root.right, subRoot)`.

**Key Points:**
- **Base Case First:** Always handle `if (!node) return ...` cleanly at the top.
- **Complexity:** Max Depth / Invert / Same Tree are $O(n)$; Subtree is $O(m \cdot n)$ (or $O(m + n)$ with tree serialization + KMP).

**Example:**
```js
function invertTree(root) {
  if (!root) return null;
  [root.left, root.right] = [invertTree(root.right), invertTree(root.left)];
  return root;
}
```

**Hindi Summary:**
Max Depth, Invert Tree aur Same Tree recursive DFS se 4-5 lines mein $O(n)$ mein solve hote hain. Subtree check karne ke liye har node par `isSameTree` helper chalate hain.
