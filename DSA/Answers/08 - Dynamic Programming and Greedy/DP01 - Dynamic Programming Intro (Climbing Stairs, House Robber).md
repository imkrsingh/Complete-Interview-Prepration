# DP01. Dynamic Programming Intro (Climbing Stairs, House Robber)

**Interview Answer (Simple):**
**Dynamic Programming (DP)** optimizes recursion when a problem has **Overlapping Subproblems** and **Optimal Substructure** by caching results so each state is computed once:
- **Top-Down (Memoization):** Recursive function + `memo` Map/array.
- **Bottom-Up (Tabulation):** Iterative `dp[]` array (often space-optimized to $O(1)$ variables!).
- **Climbing Stairs:** `dp[i] = dp[i - 1] + dp[i - 2]` (Fibonacci).
- **House Robber:** At each house `i`, either rob it (`nums[i] + prev2`) or skip it (`prev1`) -> `curr = Math.max(prev1, nums[i] + prev2)`.

**Key Points:**
- **4 Steps to Any DP:** 1) Define state `dp[i]`, 2) Write recurrence relation, 3) Base cases, 4) Optimize space if `dp[i]` only depends on last 1–2 rows/values.
- **Complexity:** Climbing Stairs & House Robber run in **$O(n)$ time** and **$O(1)$ space**.

**Example:**
```js
function rob(nums) {
  let prev2 = 0, prev1 = 0;
  for (const n of nums) {
    const curr = Math.max(prev1, n + prev2);
    prev2 = prev1;
    prev1 = curr;
  }
  return prev1;
}
```

**Hindi Summary:**
DP tab lagate hain jab recursion mein same subproblems baar-baar aayein. Top-down mein Memoization aur Bottom-up mein `dp[]` table banti hai—Climbing Stairs aur House Robber $O(n)$ time aur $O(1)$ space mein ho jaate hain.
