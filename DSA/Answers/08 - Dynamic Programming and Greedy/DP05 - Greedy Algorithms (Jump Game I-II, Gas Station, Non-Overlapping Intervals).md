# DP05. Greedy Algorithms (Jump Game I-II, Gas Station, Non-Overlapping Intervals)

**Interview Answer (Simple):**
**Greedy Algorithms** make the locally optimal choice at each step in **$O(n)$** (or $O(n \log n)$ if sorting) without backtracking:
- **Jump Game I:** Track `farthest = Math.max(farthest, i + nums[i])`; if `i > farthest`, return `false`.
- **Jump Game II (Min Jumps):** BFS-like greedy—track `curEnd` and `farthest`; when `i === curEnd`, increment `jumps++` and set `curEnd = farthest`.
- **Gas Station:** If `totalGas < totalCost`, impossible (`-1`). Otherwise reset `tank = 0` and `start = i + 1` whenever `tank < 0`.
- **Non-Overlapping Intervals:** Sort by **end time** (`a[1] - b[1]`) and greedily keep the interval that finishes earliest!

**Key Points:**
- **Interval Scheduling Trick:** Always sort by **end time** (not start time) when maximizing non-overlapping intervals.

**Example:**
```js
function canJump(nums) {
  let farthest = 0;
  for (let i = 0; i < nums.length; i++) {
    if (i > farthest) return false;
    farthest = Math.max(farthest, i + nums[i]);
  }
  return true;
}
```

**Hindi Summary:**
Jump Game mein `farthest` reach track karte hain ($O(n)$). Gas Station mein `tank < 0` hone par `start = i + 1` reset karte hain, aur Non-Overlapping Intervals mein **end time** par sort karke greedy choose karte hain.
