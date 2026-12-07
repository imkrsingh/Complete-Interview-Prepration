# LC1. Two Sum Problem (using Map in O(n))

**Interview Answer (Simple):**
Instead of using two nested loops in O(n²), I use a `Map` to store each number and its index as I loop through the array once. For every number, I calculate `complement = target - num` and check if that complement already exists in the `Map`. If it does, I immediately return both indices; otherwise I save the current number and its index in the `Map`.

**Key Points:**
- Time complexity is `O(n)` and space complexity is `O(n)`.
- `Map.has()` and `Map.get()` give average `O(1)` lookup time.
- Check for the complement before inserting the current element so we don't reuse the same index.
- Return `[]` or `null` if no valid pair is found.

**Example:**
```js
function twoSum(nums, target) {
  const seen = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
  return [];
}
console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
```

**Hindi Summary:**
Do nested loops (`O(n²)`) ke bajaye ek `Map` use karo jo har number aur uska index store kare. Har step par `target - num` check karo—agar `Map` mein mil gaya toh dono indices return kar do.
