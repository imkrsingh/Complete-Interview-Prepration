# JP10. Swap Two Numbers Using Temporary Variable

**Interview Answer (Simple):**
Store `a` in a temporary variable `temp`, assign `b` to `a`, and then assign `temp` to `b`.

**Code:**
```javascript
let a = 5;
let b = 10;

let temp = a;
a = b;
b = temp;

console.log("a:", a); // a: 10
console.log("b:", b); // b: 5
```

**Hindi Summary:**
`a` ki value `temp` mein save karke `a = b` aur `b = temp` karne se dono numbers swap ho jaate hain.
