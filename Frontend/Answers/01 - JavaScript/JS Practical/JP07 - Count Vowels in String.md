# JP07. Count Vowels in String

**Interview Answer (Simple):**
Define `vowels = "aeiou"`, loop through each character of the string, and increment `count` whenever `vowels.includes(str[i])` is true.

**Code:**
```javascript
let str = "javascript";
let count = 0;
let vowels = "aeiou";

for (let i = 0; i < str.length; i++) {
  if (vowels.includes(str[i])) {
    count++;
  }
}

console.log("Vowel Count", count); // Vowel Count 3
```

**Hindi Summary:**
`vowels = "aeiou"` lekar string ke har character ko check karte hain; agar character `vowels` mein hai toh `count++` karte hain.
