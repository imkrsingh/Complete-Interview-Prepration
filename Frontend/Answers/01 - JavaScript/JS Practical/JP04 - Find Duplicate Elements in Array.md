# JP04. Find Duplicate Elements in Array

**Interview Answer (Simple):**
Use nested loops to compare each element `arr[i]` with elements after it (`arr[j]`); if they match and aren't already in `duplicates`, push to `duplicates`.

**Code:**
```javascript
let arr = [1, 2, 3, 2, 4, 1];
let duplicates = [];

for (let i = 0; i < arr.length; i++) {
  for (let j = i + 1; j < arr.length; j++) {
    if (arr[i] === arr[j] && duplicates.indexOf(arr[i]) === -1) {
      duplicates.push(arr[i]);
    }
  }
}

console.log(duplicates); // [2, 1]
```

**Hindi Summary:**
Nested loop se har element ko aage ke elements se compare karte hain; agar match mile aur woh `duplicates` array mein na ho toh push kar dete hain.
