# DA02. Two Sum, Contains Duplicate and Valid Anagram (HashMap Pattern)

**Interview Answer (Simple):**
The **HashMap / HashSet Pattern** trades $O(n)$ extra memory to reduce $O(n^2)$ nested-loop searches down to **$O(n)$** single-pass solutions:
- **Contains Duplicate:** Add numbers to a `Set`; if `set.has(num)` is true, return `true`.
- **Two Sum:** Loop once; for each `num`, check if `target - num` is already in a `Map` (`num -> index`).
- **Valid Anagram:** Count character frequencies of `s` (`+1`) and `t` (`-1`) in a 26-letter array or `Map` and verify all counts equal `0`.

**Key Points:**
- **Why `Map` over plain `{}` in JS?** `Map` avoids prototype key collisions (`__proto__`, `constructor`), preserves insertion order, and handles non-string keys cleanly.
- **Complexity:** Time $O(n)$, Space $O(n)$ (or $O(1)$ space for lowercase-only Valid Anagram using a fixed 26-int array).

**Example:**
```js
function twoSum(nums, target) {
  const map = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (map.has(need)) return [map.get(need), i];
    map.set(nums[i], i);
  }
  return [];
}
```

**Hindi Summary:**
HashMap/Set use karke nested loop $O(n^2)$ ko $O(n)$ mein badalte hain: Two Sum mein `target - num` Map mein check karte hain, Contains Duplicate mein `Set`, aur Valid Anagram mein frequency count match karte hain.
