# JP32. Move All Zeros to End of Array

**Interview Answer (Simple):**
Keep a `pos` pointer starting at `0`. Loop through the array: whenever a non-zero element is found, swap it with `arr[pos]` and increment `pos`.

**Code:**
```javascript
function moveZeros(arr) {
  let pos = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      [arr[pos], arr[i]] = [arr[i], arr[pos]];
      pos++;
    }
  }
  return arr;
}

console.log(moveZeros([0, 1, 0, 3, 12])); // [1, 3, 12, 0, 0]
```

**Hindi Summary:**
Ek `pos = 0` pointer rakhkar loop chalate hain: jab bhi non-zero number mile use `arr[pos]` se swap karke `pos++` karte hain, jisse saare zeros end mein chale jaate hain.
