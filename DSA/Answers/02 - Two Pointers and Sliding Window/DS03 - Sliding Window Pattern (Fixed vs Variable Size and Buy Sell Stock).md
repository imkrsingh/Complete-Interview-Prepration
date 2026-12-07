# DS03. Sliding Window Pattern (Fixed vs Variable Size and Buy Sell Stock)

**Interview Answer (Simple):**
**Sliding Window** maintains a contiguous subarray/substring between `[l, r]` so you don't recompute sums/counts from scratch ($O(n^2) \to O(n)$):
- **Fixed Window (size `k`):** Expand `r`; once `r - l + 1 === k`, update answer, then slide `l++` (`Max Sum Subarray of size K`).
- **Variable Window:** Expand `r` to include elements; whenever the window becomes **invalid** (or valid, for minimum window), shrink `l++` until the condition is restored.
- **Best Time to Buy and Sell Stock:** Track `minPrice` seen so far (`l`) and maximize `price[r] - minPrice` in one $O(n)$ pass.

**Key Points:**
- **Spot the Pattern:** Words like *"contiguous subarray"*, *"longest/shortest substring"*, *"at most K"* almost always mean Sliding Window.
- **Complexity:** Each pointer (`l` and `r`) moves forward at most `n` times -> strictly **$O(n)$**.

**Example:**
```js
function maxProfit(prices) {
  let minP = Infinity, best = 0;
  for (const p of prices) {
    minP = Math.min(minP, p);
    best = Math.max(best, p - minP);
  }
  return best;
}
```

**Hindi Summary:**
Contiguous subarray/substring wale questions mein **Sliding Window** (`l` aur `r`) lagate hain. Fixed window mein size `k` maintain karte hain, aur variable window mein condition break hone par `l` ko shrink karte hain ($O(n)$).
