# DT04. Validate BST, Kth Smallest in BST and Lowest Common Ancestor (LCA)

**Interview Answer (Simple):**
- **Validate BST:** Don't just check `left.val < root.val < right.val` (fails on deep subtrees!). Pass valid range **`(min, max)`** down recursively: left child gets `(min, root.val)` and right child gets `(root.val, max)`.
- **Kth Smallest in BST:** Since **Inorder traversal** of a BST visits nodes in sorted ascending order, run iterative Inorder and return the $k$-th popped node.
- **Lowest Common Ancestor (LCA):**
  - **In a BST ($O(h)$):** If both `p, q < root`, go left; if both `> root`, go right; otherwise `root` is the split point (LCA)!
  - **In a Binary Tree ($O(n)$):** Recurse left & right; if both return non-null, `root` is LCA; else return whichever side is non-null.

**Key Points:**
- **BST Property:** Left subtree < `root.val` < Right subtree (for *all* descendants, not just direct children).

**Example:**
```js
function isValidBST(node, min = -Infinity, max = Infinity) {
  if (!node) return true;
  if (node.val <= min || node.val >= max) return false;
  return isValidBST(node.left, min, node.val) && isValidBST(node.right, node.val, max);
}
```

**Hindi Summary:**
Validate BST mein har node par `(min, max)` bounds pass karte hain. Kth Smallest Inorder traversal se milta hai, aur BST mein LCA woh pehla node hai jahan `p` aur `q` alag-alag directions mein split hote hain.
