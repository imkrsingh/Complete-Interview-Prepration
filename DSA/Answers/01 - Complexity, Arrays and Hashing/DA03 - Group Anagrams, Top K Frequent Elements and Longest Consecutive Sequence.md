# DA03. Group Anagrams, Top K Frequent Elements and Longest Consecutive Sequence

**Interview Answer (Simple):**
- **Group Anagrams:** Two words are anagrams if they share the same sorted string (or 26-char frequency signature). Use a `Map<key, string[]>` to group them in $O(n \cdot k \log k)$ (or $O(n \cdot k)$ with freq key).
- **Top K Frequent Elements:** Count frequencies in a `Map`, then use **Bucket Sort** (`buckets[freq].push(num)`) and walk backwards from `n` to `1` to get Top K in **$O(n)$** time!
- **Longest Consecutive Sequence:** Put all numbers in a `Set`. Only start counting `num + 1, num + 2...` when `!set.has(num - 1)` (the start of a sequence)—giving **$O(n)$** total time!

**Key Points:**
- **Bucket Sort Trick (Top K):** Avoids sorting ($O(n \log n)$) because frequency can never exceed `nums.length`.
- **Sequence Start Check (`!set.has(n - 1)`):** Ensures each number is visited at most twice, keeping Longest Consecutive strictly $O(n)$.

**Example:**
```js
function longestConsecutive(nums) {
  const set = new Set(nums);
  let best = 0;
  for (const n of set) {
    if (!set.has(n - 1)) {
      let len = 1;
      while (set.has(n + len)) len++;
      best = Math.max(best, len);
    }
  }
  return best;
}
```

**Hindi Summary:**
Group Anagrams mein sorted/freq key ko Map mein group karte hain. Top K Frequent mein Bucket Sort se $O(n)$ milta hai, aur Longest Consecutive mein `Set` ke andar sirf sequence start (`!set.has(n-1)`) se count shuru karte hain.
