# DB01. Binary Search Template and Search in Rotated Sorted Array

**Interview Answer (Simple):**
**Binary Search** cuts a sorted search space in half every step (**$O(\log n)$ time, $O(1)$ space**). Use `l <= r` and `mid = l + ((r - l) >> 1)` (avoids integer overflow).
In **Search in Rotated Sorted Array** (e.g., `[4,5,6,7,0,1,2]`), at least **one half (`[l..mid]` or `[mid..r]`) is always sorted**! Check which half is sorted (`nums[l] <= nums[mid]`): if `target` lies inside that sorted half, search there; otherwise search the other half.

**Key Points:**
- **Lower Bound / First Occurrence:** When finding the leftmost match, don't return early—record `ans = mid` and keep moving `r = mid - 1`.
- **Complexity:** **$O(\log n)$ time**, **$O(1)$ space**.

**Example:**
```js
function searchRotated(nums, target) {
  let l = 0, r = nums.length - 1;
  while (l <= r) {
    const mid = (l + r) >> 1;
    if (nums[mid] === target) return mid;
    if (nums[l] <= nums[mid]) {
      if (nums[l] <= target && target < nums[mid]) r = mid - 1;
      else l = mid + 1;
    } else {
      if (nums[mid] < target && target <= nums[r]) l = mid + 1;
      else r = mid - 1;
    }
  }
  return -1;
}
```

**Hindi Summary:**
Binary Search $O(\log n)$ mein sorted array search karta hai. Rotated Sorted Array mein hamesha kam se kam ek half (`left` ya `right`) sorted hota hai—check karein ki `target` sorted half mein hai ya nahi.
