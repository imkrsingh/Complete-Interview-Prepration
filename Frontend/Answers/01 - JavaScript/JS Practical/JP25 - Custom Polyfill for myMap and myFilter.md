# JP25. Custom Polyfill for `Array.prototype.myMap` and `myFilter`

**Interview Answer (Simple):**
Create a `result` array, loop through `this` (the calling array), invoke the callback `(this[i], i, this)`, and push either the transformed value (`myMap`) or elements passing the condition (`myFilter`).

**Code:**
```javascript
Array.prototype.myMap = function (callback) {
  let result = [];
  for (let i = 0; i < this.length; i++) {
    result.push(callback(this[i], i, this));
  }
  return result;
};

Array.prototype.myFilter = function (callback) {
  let result = [];
  for (let i = 0; i < this.length; i++) {
    if (callback(this[i], i, this)) {
      result.push(this[i]);
    }
  }
  return result;
};

console.log([1, 2, 3].myMap((x) => x * 2));      // [2, 4, 6]
console.log([1, 2, 3, 4].myFilter((x) => x > 2)); // [3, 4]
```

**Hindi Summary:**
`Array.prototype` par custom `myMap` aur `myFilter` banakar `this` par loop chalate hain: `myMap` har transformed item ko push karta hai aur `myFilter` sirf condition pass karne wale items ko.
