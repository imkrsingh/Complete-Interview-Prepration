# DS04. Longest Substring Without Repeating Characters and Character Replacement

**Interview Answer (Simple):**
Both are top **Variable Sliding Window** interview questions:
- **Longest Substring Without Repeating Characters:** Keep a `Map<char, lastIndex>` (or `Set`). As `r` advances, if `s[r]` is already inside the current window (`>= l`), jump `l = map.get(s[r]) + 1`, update `map.set(s[r], r)`, and track `maxLen`.
- **Longest Repeating Character Replacement:** Window `[l..r]` is valid if `(windowLength - maxFreqCharInWindow) <= k`. If it exceeds `k`, shrink `l++`—giving **$O(n)$ time**.

**Key Points:**
- **Jump Optimization:** Using `Map<char, lastIndex>` lets `l` jump straight past the duplicate instead of advancing 1-by-1.
- **Character Replacement Trick:** You don't even need to decrement `maxFreq` when shrinking `l`—because only a *larger* `maxFreq` can ever beat the best window!

**Example:**
```js
function lengthOfLongestSubstring(s) {
  const last = new Map();
  let l = 0, best = 0;
  for (let r = 0; r < s.length; r++) {
    if (last.has(s[r]) && last.get(s[r]) >= l) l = last.get(s[r]) + 1;
    last.set(s[r], r);
    best = Math.max(best, r - l + 1);
  }
  return best;
}
```

**Hindi Summary:**
Longest Substring Without Repeating mein `Map` se duplicate ka last index track karke `l` ko seedha aage jump karwate hain ($O(n)$). Character Replacement mein `(windowLen - maxFreq) <= k` check karte hain.
