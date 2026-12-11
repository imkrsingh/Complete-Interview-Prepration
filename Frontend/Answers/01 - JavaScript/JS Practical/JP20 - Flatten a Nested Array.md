# JP20. Flatten a Nested Array (Without .flat())

**Interview Answer (Simple):**
Use recursion: loop through each item; if `Array.isArray(item)` is true, recursively flatten it and push into `result`, otherwise push the item directly.

**Code:**
```javascript
function flattenArray(arr) {
  let result = [];

  for (let item of arr) {
    if (Array.isArray(item)) {
      result.push(...flattenArray(item));
    } else {
      result.push(item);
    }
  }
  return result;
}

console.log(flattenArray([1, [2, [3, 4]], 5])); // [1, 2, 3, 4, 5]
```

**Hindi Summary:**
Recursion ka use karke har item check karte hain: agar woh array hai (`Array.isArray`) toh use dobara flatten karke spread (`...`) se `result` mein push karte hain, warna seedha push kar dete hain.
