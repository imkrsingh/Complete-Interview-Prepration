# JP02. Remove Duplicates from Array

**Interview Answer (Simple):**
Create an empty `result` array, loop through the input array, and push each element only if `result.indexOf(arr[i]) === -1` (not already present).

**Code:**
```javascript
let arr = [1, 2, 3, 2, 4, 1, 5];
let result = [];

for (let i = 0; i < arr.length; i++) {
  if (result.indexOf(arr[i]) === -1) {
    result.push(arr[i]);
  }
}

console.log(result); // [1, 2, 3, 4, 5]
```

**Hindi Summary:**
Ek khali `result` array banakar loop chalate hain aur element ko tabhi push karte hain jab woh `result` mein pehle se maujood na ho (`indexOf === -1`).
