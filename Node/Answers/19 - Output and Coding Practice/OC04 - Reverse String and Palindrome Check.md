# OC4. Reverse String and Palindrome Check

**Interview Answer (Simple):**
For a quick solution, split the string into characters, reverse, and join, or use a two-pointer loop from both ends for O(1) extra space. For palindrome checks, normalize case and non-alphanumeric characters first, then compare pointers moving inward.

**Key Points:**
- Two-pointer check takes O(n) time and O(1) space without building a reversed copy.
- Normalize with `str.toLowerCase().replace(/[^a-z0-9]/g, "")` for phrase palindromes.
- Watch out for empty strings or single characters—both are valid palindromes.

**Example:**
```js
const reverseStr = (s) => {
  let out = "";
  for (let i = s.length - 1; i >= 0; i--) out += s[i];
  return out;
};

const isPalindrome = (s) => {
  const clean = s.toLowerCase().replace(/[^a-z0-9]/g, "");
  let l = 0, r = clean.length - 1;
  while (l < r) if (clean[l++] !== clean[r--]) return false;
  return true;
};

console.log(reverseStr("node")); // "edon"
console.log(isPalindrome("Race car")); // true
```

**Hindi Summary:**
String reverse karne ke liye loop ya `split().reverse().join()` use kar sakte hain. Palindrome check karne ke liye string ko lowercase aur clean karke two-pointer (`left` aur `right`) se compare karna best hai kyunki isme extra space nahi lagta.
