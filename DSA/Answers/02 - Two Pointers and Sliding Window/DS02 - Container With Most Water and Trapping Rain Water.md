# DS02. Container With Most Water and Trapping Rain Water

**Interview Answer (Simple):**
Both are classic **Two Pointers** problems from opposite ends:
- **Container With Most Water:** Area is `Math.min(h[l], h[r]) * (r - l)`. Move the **shorter** pointer inward (`h[l] < h[r] ? l++ : r--`) because keeping the shorter wall can never give a larger area as width shrinks.
- **Trapping Rain Water:** Water above index `i` is `Math.min(leftMax, rightMax) - h[i]`. Maintain `leftMax` and `rightMax` with Two Pointers (`l = 0, r = n - 1`); whichever side has the smaller bar determines the trapped water in **$O(n)$ time and $O(1)$ space**.

**Key Points:**
- **Why move the smaller height?** Because the bottleneck is always `min(height[l], height[r])`.
- **Complexity:** Both run in **$O(n)$ time** and **$O(1)$ space**.

**Example:**
```js
function trap(h) {
  let l = 0, r = h.length - 1, lMax = 0, rMax = 0, water = 0;
  while (l < r) {
    if (h[l] < h[r]) {
      lMax = Math.max(lMax, h[l]);
      water += lMax - h[l++];
    } else {
      rMax = Math.max(rMax, h[r]);
      water += rMax - h[r--];
    }
  }
  return water;
}
```

**Hindi Summary:**
Container With Most Water aur Trapping Rain Water dono mein Two Pointers lagte hain aur hamesha **chhoti wall wale pointer** ko aage badhate hain ($O(n)$ time, $O(1)$ space).
