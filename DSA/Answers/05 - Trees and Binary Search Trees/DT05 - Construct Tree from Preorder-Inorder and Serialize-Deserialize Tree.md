# DT05. Construct Tree from Preorder-Inorder and Serialize-Deserialize Tree

**Interview Answer (Simple):**
- **Construct Tree from Preorder & Inorder:** The first element of `preorder` is always the `root`. Find that `root.val` in `inorder` (using a pre-built `Map` for $O(1)$ lookup): elements to its left belong to `root.left`, elements to its right belong to `root.right`. Recurse in **$O(n)$ time**.
- **Serialize and Deserialize Binary Tree:** Use **Preorder DFS** (or BFS) pushing `"#"` for `null` nodes into a comma-separated string (`"1,2,#,#,3,#,#"`). To deserialize, read tokens sequentially with an index pointer—if `"#"`, return `null`, else create `TreeNode` and build `.left` then `.right`.

**Key Points:**
- **Inorder Index Map:** Without a `Map`, finding `root` in `inorder` takes $O(n)$ per node ($O(n^2)$ total); with a `Map`, it's $O(n)$ total!
- **Null Markers (`#`):** Storing `"#"` makes Preorder alone uniquely reconstruct any binary tree.

**Example:**
```js
function serialize(root) {
  const out = [];
  function dfs(n) {
    if (!n) return out.push("#");
    out.push(n.val);
    dfs(n.left);
    dfs(n.right);
  }
  dfs(root);
  return out.join(",");
}
```

**Hindi Summary:**
Preorder ka pehla element hamesha `root` hota hai, aur Inorder `Map` se left/right subtree split milta hai ($O(n)$). Serialize/Deserialize mein Preorder ke saath `null` ke liye `"#"` store karte hain.
