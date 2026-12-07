# DA04. Product of Array Except Self and Kadanes Algorithm (Max Subarray)

**Interview Answer (Simple):**
- **Product of Array Except Self (without division):** Do two passes using **Prefix & Suffix** products. First pass (left -> right) stores the product of all elements before `i` in `res[i]`; second pass (right -> left) multiplies by a running `suffix` product—achieving **$O(n)$ time and $O(1)$ extra space**.
- **Kadane's Algorithm (Maximum Subarray Sum):** Track `currSum` as you scan left to right. If `currSum` becomes negative, reset it to `0` (or `Math.max(num, currSum + num)`) because a negative prefix only hurts future sums, and update `maxSum`.

**Key Points:**
- **Prefix Sum / Product:** Pre-computing cumulative sums/products turns range queries (`sum(L..R)`) into $O(1)$ (`prefix[R+1] - prefix[L]`).
- **Kadane's All-Negative Edge Case:** Initialize `maxSum = nums[0]` and use `curr = Math.max(nums[i], curr + nums[i])` so all-negative arrays work properly.

**Example:**
```js
function maxSubArray(nums) {
  let curr = nums[0], best = nums[0];
  for (let i = 1; i < nums.length; i++) {
    curr = Math.max(nums[i], curr + nums[i]);
    best = Math.max(best, curr);
  }
  return best;
}
```

**Hindi Summary:**
Product Except Self mein bina division ke Prefix (left-to-right) aur Suffix (right-to-left) multiply karte hain. Kadane's Algorithm mein agar `currSum` negative ho toh reset karke naya subarray start karte hain ($O(n)$).
