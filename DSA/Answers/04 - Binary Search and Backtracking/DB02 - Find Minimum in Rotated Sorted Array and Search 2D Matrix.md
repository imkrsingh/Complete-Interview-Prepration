# DB02. Find Minimum in Rotated Sorted Array and Search 2D Matrix

**Interview Answer (Simple):**
- **Find Minimum in Rotated Sorted Array:** Compare `nums[mid]` with `nums[r]`. If `nums[mid] > nums[r]`, the rotation pivot (minimum) must be in the right half (`l = mid + 1`); otherwise the minimum is at `mid` or to the left (`r = mid`). Loop `while (l < r)` and return `nums[l]`.
- **Search a 2D Matrix (fully sorted):** Treat the `m × n` matrix as a single sorted 1D array of length `m * n`. Convert `mid` to 2D coordinates: `row = Math.floor(mid / n)`, `col = mid % n`—running in **$O(\log(m \cdot n))$**.

**Key Points:**
- **Staircase Search (Row & Col sorted only):** Start at top-right `(0, cols - 1)`: if `val > target`, move left (`col--`); if `val < target`, move down (`row++`) in $O(m + n)$.

**Example:**
```js
function findMin(nums) {
  let l = 0, r = nums.length - 1;
  while (l < r) {
    const mid = (l + r) >> 1;
    if (nums[mid] > nums[r]) l = mid + 1;
    else r = mid;
  }
  return nums[l];
}
```

**Hindi Summary:**
Rotated array mein minimum dhoondhne ke liye `nums[mid]` ko `nums[r]` se compare karte hain ($O(\log n)$). Sorted 2D matrix ko `row = mid / cols`, `col = mid % cols` se 1D binary search banate hain.
