# JP05. Find Second Highest Number in Array

**Interview Answer (Simple):**
Track `max` and `second` initialized to `-Infinity`. In one loop, if `arr[i] > max`, shift `max` to `second` and update `max`; otherwise if `arr[i] > second && arr[i] !== max`, update `second`.

**Code:**
```javascript
let arr = [10, 5, 20, 8];
let max = -Infinity;
let second = -Infinity;

for (let i = 0; i < arr.length; i++) {
  if (arr[i] > max) {
    second = max;
    max = arr[i];
  } else if (arr[i] > second && arr[i] !== max) {
    second = arr[i];
  }
}

console.log("Second highest:", second); // Second highest: 10
```

**Hindi Summary:**
`max` aur `second` ko `-Infinity` se start karke ek hi loop mein check karte hain: naya `max` milne par purana `max`, `second` ban jaata hai, warna agar element `second` se bada aur `max` se alag ho toh `second` update hota hai.
