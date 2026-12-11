# JP08. Find Missing Number in Sorted Array

**Interview Answer (Simple):**
Loop through the sorted sequence array and check if the gap between consecutive elements (`arr[i + 1] - arr[i]`) is greater than `1`; if so, `arr[i] + 1` is the missing number.

**Code:**
```javascript
let arr = [1, 2, 3, 4, 6];

for (let i = 0; i < arr.length; i++) {
  if (arr[i + 1] - arr[i] > 1) {
    console.log(arr[i] + 1); // 5
  }
}
```

**Hindi Summary:**
Sorted array mein loop chalakar check karte hain ki agle aur current element ka difference `1` se zyada hai ya nahi — jahan difference > 1 ho wahan `arr[i] + 1` missing number hota hai.
