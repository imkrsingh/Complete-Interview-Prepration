# JP09. Frequency Count in Array

**Interview Answer (Simple):**
Create an empty `freq` object, iterate through the array, and increment each element's count using `freq[item] = (freq[item] || 0) + 1`.

**Code:**
```javascript
let arr = [1, 2, 2, 3, 1, 4, 2];
let freq = {};

for (let i = 0; i < arr.length; i++) {
  let item = arr[i];
  freq[item] = (freq[item] || 0) + 1;
}

console.log(freq); // { '1': 2, '2': 3, '3': 1, '4': 1 }
```

**Hindi Summary:**
Ek khali `freq` object banakar array ke har item ki ginti `(freq[item] || 0) + 1` se store karte hain.
