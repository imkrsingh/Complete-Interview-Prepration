# DP03. 2D Grid DP (Unique Paths, Minimum Path Sum, Edit Distance)

**Interview Answer (Simple):**
- **Unique Paths (`m × n` grid):** Ways to reach `(r, c)` = `dp[r-1][c] + dp[r][c-1]` (can be space-optimized to a single 1D array of size `n`!).
- **Minimum Path Sum:** `grid[r][c] += Math.min(grid[r-1][c], grid[r][c-1])`.
- **Edit Distance (Levenshtein — `word1` -> `word2`):** If `word1[i-1] === word2[j-1]`, `dp[i][j] = dp[i-1][j-1]`; else `1 + Math.min(dp[i-1][j] /*delete*/, dp[i][j-1] /*insert*/, dp[i-1][j-1] /*replace*/)`.

**Key Points:**
- **Complexity:** $O(m \cdot n)$ time; $O(n)$ space when using a rolling 1D row.
- **Edit Distance Base Cases:** `dp[i][0] = i` (delete all) and `dp[0][j] = j` (insert all).

**Example:**
```js
function uniquePaths(m, n) {
  const dp = new Array(n).fill(1);
  for (let r = 1; r < m; r++) {
    for (let c = 1; c < n; c++) dp[c] += dp[c - 1];
  }
  return dp[n - 1];
}
```

**Hindi Summary:**
2D Grid DP mein `(r, c)` cell upar `(r-1, c)` aur left `(r, c-1)` se aata hai (1D array se $O(n)$ space mein ho jaata hai). Edit Distance mein match hone par `dp[i-1][j-1]`, warna `1 + min(insert, delete, replace)` lete hain.
