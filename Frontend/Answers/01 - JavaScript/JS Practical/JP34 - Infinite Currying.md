# JP34. Infinite Currying (`sum(1)(2)(3)()`)

**Interview Answer (Simple):**
Return an inner function that accumulates `a + b` when called with an argument `b`, and returns `a` when called with no argument (`b === undefined`).

**Code:**
```javascript
function sum(a) {
  return function (b) {
    if (b !== undefined) {
      return sum(a + b);
    }
    return a;
  };
}

console.log(sum(1)(2)(3)(4)()); // 10
```

**Hindi Summary:**
Inner function return karte hain: jab tak naya argument `b` mile tab tak `sum(a + b)` return hota rehta hai, aur khali call `()` par final `a` return ho jaata hai.
