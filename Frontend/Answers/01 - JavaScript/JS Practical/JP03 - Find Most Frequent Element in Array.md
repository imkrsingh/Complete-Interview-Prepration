# JP03. Find Most Frequent Element in Array

**Interview Answer (Simple):**
Use a frequency object `freq` to count occurrences of each element while tracking `maxCount` and `mostFreq` whenever a count exceeds `maxCount`.

**Code:**
```javascript
let arr = [3, 'a', 'a', 'a', 2, 3, 'a', 3, 'a', 2, 4, 9, 3];
let freq = {};
let maxCount = 0;
let mostFreq;

for (let i = 0; i < arr.length; i++) {
  let item = arr[i];
  freq[item] = (freq[item] || 0) + 1;

  if (freq[item] > maxCount) {
    maxCount = freq[item];
    mostFreq = item;
  }
}

console.log("Most frequent Item:", mostFreq); // Most frequent Item: a
console.log("Count:", maxCount);              // Count: 5
```

**Hindi Summary:**
Ek `freq` object mein har item ki count store karte hain aur saath-saath `maxCount` aur `mostFreq` update karte rehte hain.
