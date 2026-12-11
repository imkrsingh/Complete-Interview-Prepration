# JP29. Chunk an Array into Smaller Arrays

**Interview Answer (Simple):**
Loop through the array incrementing by `size` (`i += size`) and push `arr.slice(i, i + size)` into the `result` array.

**Code:**
```javascript
function chunkArray(arr, size) {
  let result = [];
  for (let i = 0; i < arr.length; i += size) {
    result.push(arr.slice(i, i + size));
  }
  return result;
}

console.log(chunkArray([1, 2, 3, 4, 5], 2)); // [[1, 2], [3, 4], [5]]
```

**Hindi Summary:**
Loop ko `i += size` se badhakar har step par `arr.slice(i, i + size)` ko `result` array mein push karte jaate hain.
