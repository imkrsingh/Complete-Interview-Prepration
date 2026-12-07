# DX02. String Algorithms (Longest Palindromic Substring, KMP and Rabin-Karp)

**Interview Answer (Simple):**
- **Longest Palindromic Substring:** Use **Expand Around Center** from every index `i` (odd length `l=i, r=i` and even length `l=i, r=i+1`) while `s[l] === s[r]`—running in **$O(n^2)$ time and $O(1)$ space**.
- **KMP (Knuth-Morris-Pratt):** Finds `pattern` in `text` in **$O(n + m)$** worst-case time by precomputing an **LPS (Longest Prefix Suffix)** array so mismatches never backtrack `text`.
- **Rabin-Karp (Rolling Hash):** Computes a rolling hash for each window of length `m` in $O(1)$, matching in $O(n + m)$ average time (great for **multi-pattern** or duplicate substring search).

**Key Points:**
- **Palindromic Substrings Count:** Same Expand Around Center template counts all palindromic substrings!
- **When KMP matters:** Avoids the $O(n \cdot m)$ worst case of naive `indexOf` on adversarial strings like `"aaaaaab"`.

**Example:**
```js
function longestPalindrome(s) {
  let start = 0, maxLen = 0;
  const expand = (l, r) => {
    while (l >= 0 && r < s.length && s[l] === s[r]) { l--; r++; }
    if (r - l - 1 > maxLen) { start = l + 1; maxLen = r - l - 1; }
  };
  for (let i = 0; i < s.length; i++) { expand(i, i); expand(i, i + 1); }
  return s.slice(start, start + maxLen);
}
```

**Hindi Summary:**
Longest Palindromic Substring ke liye **Expand Around Center** ($O(n^2)$ time, $O(1)$ space) best hai. Exact pattern matching ke liye **KMP (LPS array)** $O(n + m)$ worst-case aur **Rabin-Karp** Rolling Hash use karte hain.
