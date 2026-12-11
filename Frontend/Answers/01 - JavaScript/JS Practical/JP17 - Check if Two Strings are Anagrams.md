# JP17. Check if Two Strings are Anagrams

**Interview Answer (Simple):**
Two strings are anagrams if they have the exact same character frequencies. First check equal lengths, count characters of the first string in an object, then decrement counts using the second string.

**Code:**
```javascript
function isAnagram(s1, s2) {
  if (s1.length !== s2.length) return false;

  let count = {};
  for (let ch of s1) {
    count[ch] = (count[ch] || 0) + 1;
  }

  for (let ch of s2) {
    if (!count[ch]) return false;
    count[ch]--;
  }
  return true;
}

console.log(isAnagram("listen", "silent")); // true
console.log(isAnagram("hello", "world"));   // false
```

**Hindi Summary:**
Pehle length check karte hain, fir pehli string ke characters ki count object mein store karke doosri string se match karke ghatate hain; sab match ho toh Anagram hai.
