# DX01. Bit Manipulation Classics (XOR Single Number, Counting Bits, Power of Two)

**Interview Answer (Simple):**
**Bit Manipulation** solves problems in **$O(1)$ space** using bitwise operators (`&`, `|`, `^`, `<<`, `>>`):
- **Single Number (XOR `^`):** `a ^ a = 0` and `a ^ 0 = a`. XORing all elements cancels every duplicate pair and leaves the unique number in $O(n)$ time, $O(1)$ space!
- **Power of Two:** `n > 0 && (n & (n - 1)) === 0` (since a power of 2 has exactly one `1` bit, `n - 1` flips all trailing bits).
- **Counting Bits (`0..n`):** `dp[i] = dp[i >> 1] + (i & 1)` in $O(n)$ time.
- **Number of 1 Bits (Hamming Weight):** Loop `n &= (n - 1)` to clear the lowest set bit each step.

**Key Points:**
- **Missing Number (`0..n`):** XOR all indices `0..n` with all `nums[i]`—the missing number survives!
- **JS 32-bit Note:** Bitwise operators in JS treat numbers as 32-bit signed ints (`>>> 0` for unsigned right shift).

**Example:**
```js
function singleNumber(nums) {
  return nums.reduce((acc, n) => acc ^ n, 0);
}
const isPowerOfTwo = (n) => n > 0 && (n & (n - 1)) === 0;
```

**Hindi Summary:**
Bit Manipulation se $O(1)$ space mein problems solve hote hain: `a ^ a = 0` se Single Number / Missing Number milta hai, aur `(n & (n - 1)) === 0` se Power of Two check hota hai.
