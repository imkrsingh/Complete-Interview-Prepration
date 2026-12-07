# DS01. Two Pointers Pattern (Valid Palindrome, Two Sum II, 3Sum)

**Interview Answer (Simple):**
**Two Pointers** uses two indices (`left` and `right`) moving toward each other (or in the same direction) to achieve **$O(n)$ time and $O(1)$ space** on sorted arrays or strings.
- **Valid Palindrome:** Compare alphanumeric characters at `l` and `r`, moving inward.
- **Two Sum II (Sorted):** If `nums[l] + nums[r] < target`, `l++`; if `> target`, `r--`.
- **3Sum:** Sort the array ($O(n \log n)$), fix `i`, and run Two Sum (`l = i + 1`, `r = n - 1`) for `-nums[i]` while skipping duplicate values—giving **$O(n^2)$** time.

**Key Points:**
- **Duplicate Skipping in 3Sum:** Skip `i` if `nums[i] === nums[i - 1]`, and after finding a triplet skip equal `nums[l]` values.
- **When to use:** Sorted arrays, reversing arrays/strings, partitioning (`0s, 1s, 2s` Dutch National Flag).

**Example:**
```js
function twoSumSorted(nums, target) {
  let l = 0, r = nums.length - 1;
  while (l < r) {
    const sum = nums[l] + nums[r];
    if (sum === target) return [l, r];
    sum < target ? l++ : r--;
  }
  return [];
}
```

**Hindi Summary:**
Two Pointers mein `left` aur `right` pointers use karke sorted arrays par $O(1)$ extra space mein kaam hota hai. **3Sum** mein pehle sort karke ek element fix karte hain aur baaki par Two Sum lagate hain ($O(n^2)$).
