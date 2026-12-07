# DB03. Binary Search on Answer (Koko Eating Bananas, Ship Packages)

**Interview Answer (Simple):**
When a problem asks *"Find the **minimum** speed / capacity / days such that a condition is possible"*, you can apply **Binary Search on the Answer Space** (`[minPossible, maxPossible]`) even without a sorted array!
In **Koko Eating Bananas**: speed `k` lies between `1` and `Math.max(...piles)`. For a candidate `mid` speed, write an $O(n)$ helper `canFinish(mid)` to check if total hours $\le h$. If yes, try a smaller speed (`ans = mid; r = mid - 1`); if no, increase speed (`l = mid + 1`).

**Key Points:**
- **Monotonicity:** If speed `k` works, every speed `> k` also works—that's why Binary Search applies!
- **Complexity:** $O(n \log(\max))$, where $n$ is `canFinish()` cost.
- **Same Pattern:** *Capacity To Ship Packages Within D Days*, *Split Array Largest Sum*, *Aggressive Cows*.

**Example:**
```js
function minEatingSpeed(piles, h) {
  let l = 1, r = Math.max(...piles), ans = r;
  while (l <= r) {
    const mid = (l + r) >> 1;
    const hrs = piles.reduce((s, p) => s + Math.ceil(p / mid), 0);
    if (hrs <= h) { ans = mid; r = mid - 1; }
    else l = mid + 1;
  }
  return ans;
}
```

**Hindi Summary:**
Jab "minimum possible speed/capacity" poocha jaye, toh answer range `[low..high]` par **Binary Search on Answer** lagate hain aur `canFinish(mid)` helper se $O(n \log M)$ mein solve karte hain.
