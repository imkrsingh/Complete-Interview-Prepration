# DP02. 1D DP Classics (Coin Change, Longest Increasing Subsequence, Word Break)

**Interview Answer (Simple):**
- **Coin Change (Min Coins for `amount`):** Initialize `dp = Array(amount + 1).fill(Infinity); dp[0] = 0`. For each `a` from `1..amount` and each `coin`: `dp[a] = Math.min(dp[a], 1 + dp[a - coin])` -> $O(\text{amount} \cdot \text{coins})$.
- **Longest Increasing Subsequence (LIS):** `dp[i] = 1 + max(dp[j])` for all `j < i` where `nums[j] < nums[i]` ($O(n^2)$), OR **$O(n \log n)$** using **Patience Sorting + Binary Search** (`tails[]`).
- **Word Break:** `dp[i]` is `true` if `s[0..i)` can be segmented; check if any `dp[j]` is `true` and `dict.has(s.slice(j, i))`.

**Key Points:**
- **Greedy fails on Coin Change!** E.g., coins `[1, 3, 4]`, amount `6`: greedy picks `4+1+1` (3 coins), DP picks `3+3` (2 coins).

**Example:**
```js
function coinChange(coins, amount) {
  const dp = new Array(amount + 1).fill(Infinity);
  dp[0] = 0;
  for (let a = 1; a <= amount; a++) {
    for (const c of coins) {
      if (a - c >= 0) dp[a] = Math.min(dp[a], 1 + dp[a - c]);
    }
  }
  return dp[amount] === Infinity ? -1 : dp[amount];
}
```

**Hindi Summary:**
Coin Change par Greedy fail hota hai, isliye Bottom-up `dp[a] = min(1 + dp[a - c])` lagate hain. LIS $O(n^2)$ DP ya $O(n \log n)$ Binary Search se hota hai, aur Word Break `dp[j] && dict.has(s[j..i])` se.
