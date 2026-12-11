# JP01. Find Min and Max in Array

**Interview Answer (Simple):**
Initialize `min` and `max` with the first element (`arr[0]`), then loop through the array from index `1` and update `min` if `arr[i] < min` and `max` if `arr[i] > max`.

**Code:**
```javascript
let arr = [5, 2, 9, 1, 7];
let min = arr[0];
let max = arr[0];

for (let i = 1; i < arr.length; i++) {
  if (arr[i] < min) {
    min = arr[i];
  }
  if (arr[i] > max) {
    max = arr[i];
  }
}

console.log("Min:", min); // Min: 1
console.log("Max:", max); // Max: 9
```

**Hindi Summary:**
`min` aur `max` dono ko `arr[0]` se initialize karke loop chalate hain: chhota number milne par `min` update karte hain aur bada number milne par `max`.
