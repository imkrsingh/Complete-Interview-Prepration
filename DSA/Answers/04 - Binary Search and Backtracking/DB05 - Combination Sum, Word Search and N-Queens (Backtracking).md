# DB05. Combination Sum, Word Search and N-Queens (Backtracking)

**Interview Answer (Simple):**
- **Combination Sum:** Same element can be reused unlimited times, so pass `i` (not `i + 1`) to `dfs(i, remain - nums[i])`; prune early if `remain < 0`.
- **Word Search (2D Grid):** Start DFS from cells matching `word[0]`. Mark cell visited in-place (`board[r][c] = "#"`) while exploring 4 directions, then restore `board[r][c]` on backtrack!
- **N-Queens:** Place 1 queen per row; track occupied `cols`, `posDiag (r + c)`, and `negDiag (r - c)` in three `Set`s for **$O(1)$** conflict checks.

**Key Points:**
- **Pruning:** Stop exploring immediately when `remain < 0` or a grid cell mismatches—cuts runtime dramatically.
- **Diagonal Math (N-Queens):** All cells on the same main diagonal share `r - c`; anti-diagonal shares `r + c`.

**Example:**
```js
function combinationSum(candidates, target) {
  const res = [], path = [];
  function dfs(start, rem) {
    if (rem === 0) return res.push([...path]);
    if (rem < 0) return;
    for (let i = start; i < candidates.length; i++) {
      path.push(candidates[i]);
      dfs(i, rem - candidates[i]); // reuse allowed -> i
      path.pop();
    }
  }
  dfs(0, target);
  return res;
}
```

**Hindi Summary:**
Combination Sum mein reuse allowed hai isliye `dfs(i)` pass karte hain. Word Search mein grid cell ko `"#"` mark karke backtrack par restore karte hain, aur N-Queens mein `cols`, `r+c`, `r-c` Sets se $O(1)$ conflict check hota hai.
