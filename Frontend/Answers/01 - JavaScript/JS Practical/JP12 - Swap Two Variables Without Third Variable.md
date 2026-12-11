# JP12. Swap Two Variables Without Using Third Variable

**Interview Answer (Simple):**
Use arithmetic operations: set `a = a + b`, then `b = a - b` (original `a`), and finally `a = a - b` (original `b`).

**Code:**
```javascript
let a = 5;
let b = 10;

a = a + b; // 15
b = a - b; // 5
a = a - b; // 10

console.log(a, b); // 10, 5
```

**Hindi Summary:**
Bina teesre variable ke `a = a + b`, `b = a - b`, aur `a = a - b` arithmetic logic se dono variables swap ho jaate hain.
