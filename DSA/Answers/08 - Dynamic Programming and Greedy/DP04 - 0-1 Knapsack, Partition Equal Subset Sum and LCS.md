# DP04. 0-1 Knapsack, Partition Equal Subset Sum and LCS

**Interview Answer (Simple):**
- **0/1 Knapsack (each item used at most once):** Either skip item `i` or take it (`val[i] + dp[w - wt[i]]`). With a 1D `dp[W]` array, loop capacity **`w` backwards from `W` down to `wt[i]`** so each item isn't reused multiple times!
- **Partition Equal Subset Sum:** Check if `totalSum` is even, then it reduces to Subset Sum (`target = totalSum / 2`) using the exact same backwards 1D boolean `dp[]`!
- **Longest Common Subsequence (LCS):** If `s1[i-1] === s2[j-1]`, `dp[i][j] = 1 + dp[i-1][j-1]`; else `Math.max(dp[i-1][j], dp[i][j-1])`.

**Key Points:**
- **0/1 vs Unbounded Knapsack:** Loop `w` **backwards** (`W -> wt`) for 0/1 (use once); loop `w` **forwards** (`wt -> W`) for Unbounded / Coin Change (reuse allowed).

**Example:**
```js
function canPartition(nums) {
  const sum = nums.reduce((a, b) => a + b, 0);
  if (sum % 2 !== 0) return false;
  const target = sum / 2, dp = new Uint8Array(target + 1);
  dp[0] = 1;
  for (const n of nums) {
    for (let w = target; w >= n; w--) dp[w] = dp[w] || dp[w - n];
  }
  return dp[target] === 1;
}
```

**Hindi Summary:**
0/1 Knapsack aur Partition Equal Subset Sum mein 1D `dp` par capacity loop **ulta (`target` se `n` tak)** chalate hain taaki ek item ek hi baar use ho. LCS mein match par `1 + dp[i-1][j-1]`, warna `max(up, left)`.
