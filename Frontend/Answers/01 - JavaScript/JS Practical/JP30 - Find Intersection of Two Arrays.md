# JP30. Find Intersection of Two Arrays

**Interview Answer (Simple):**
Store elements of the first array in a `Set`, then loop through the second array and collect elements that exist in the `Set` (removing them from the `Set` to avoid duplicates).

**Code:**
```javascript
function intersection(arr1, arr2) {
  let set1 = new Set(arr1);
  let result = [];

  for (let item of arr2) {
    if (set1.has(item)) {
      result.push(item);
      set1.delete(item);
    }
  }
  return result;
}

console.log(intersection([1, 2, 2, 3], [2, 2, 4, 3])); // [2, 3]
```

**Hindi Summary:**
Pehle array ke elements `Set` mein daalte hain, fir doosre array par loop chalakar jo elements `Set` mein milte hain unhe `result` mein push karke `Set` se delete kar dete hain taaki duplicate na aayein.
