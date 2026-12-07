# LC2. Anagram Check and First Non-Repeating Character

**Interview Answer (Simple):**
For both problems, I use a frequency object to count character occurrences in `O(n)` time. For an anagram check, I return `false` if lengths differ, count characters of the first string, and subtract using the second string. For the first non-repeating character, I count all characters in one pass and then return the first character whose count is `1`.

**Key Points:**
- Frequency map runs in `O(n)` time, faster than sorting (`O(n log n)`).
- Return `false` early if string lengths don't match.
- Looping the string a second time preserves original character order.

**Example:**
```js
const isAnagram = (a, b) => {
  if (a.length !== b.length) return false;
  const map = {};
  for (const c of a) map[c] = (map[c] || 0) + 1;
  for (const c of b) { if (!map[c]) return false; map[c]--; }
  return true;
};
const firstUnique = (s) => {
  const map = {};
  for (const c of s) map[c] = (map[c] || 0) + 1;
  return [...s].find((c) => map[c] === 1) || null;
};
console.log(isAnagram("listen", "silent"), firstUnique("swiss")); // true "w"
```

**Hindi Summary:**
Dono questions mein character frequency object (`O(n)`) use hota hai. Anagram mein ek string se count badhao aur doosri se ghatao; first unique ke liye doosre pass mein pehla `count === 1` wala character return karo.
