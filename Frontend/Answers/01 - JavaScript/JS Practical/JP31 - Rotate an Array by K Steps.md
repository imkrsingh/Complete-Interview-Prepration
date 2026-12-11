# JP31. Rotate an Array by K Steps

**Interview Answer (Simple):**
Normalize `k = k % arr.length`, then slice the last `k` elements and concatenate them with the remaining first elements (`arr.slice(-k).concat(arr.slice(0, arr.length - k))`).

**Code:**
```javascript
function rotateArray(arr, k) {
  let n = arr.length;
  if (n === 0) return arr;
  k = k % n;
  return arr.slice(n - k).concat(arr.slice(0, n - k));
}

console.log(rotateArray([1, 2, 3, 4, 5], 2)); // [4, 5, 1, 2, 3]
```

**Hindi Summary:**
`k = k % arr.length` karke last `k` elements ko `slice()` se aage laate hain aur baaki elements ko peeche jod dete hain.
