# JP22. First Non-Repeating Character in String

**Interview Answer (Simple):**
First count each character's frequency in an object, then loop through the string again and return the first character whose count is `1`.

**Code:**
```javascript
function firstUniqueChar(str) {
  let freq = {};
  for (let ch of str) {
    freq[ch] = (freq[ch] || 0) + 1;
  }

  for (let ch of str) {
    if (freq[ch] === 1) {
      return ch;
    }
  }
  return null;
}

console.log(firstUniqueChar("aabbcdd")); // "c"
```

**Hindi Summary:**
Pehle har character ki frequency object mein store karte hain, fir dobara string par loop chalakar pehla character return karte hain jiski count `1` ho.
