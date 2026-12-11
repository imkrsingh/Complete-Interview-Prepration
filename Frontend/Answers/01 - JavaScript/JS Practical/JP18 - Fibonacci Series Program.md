# JP18. Fibonacci Series Program

**Interview Answer (Simple):**
Start with `a = 0` and `b = 1`. In each loop iteration up to `n`, store/print `a`, compute `next = a + b`, and shift `a = b`, `b = next`.

**Code:**
```javascript
function fibonacci(n) {
  let result = [];
  let a = 0, b = 1;

  for (let i = 0; i < n; i++) {
    result.push(a);
    let next = a + b;
    a = b;
    b = next;
  }
  return result;
}

console.log(fibonacci(7)); // [0, 1, 1, 2, 3, 5, 8]
```

**Hindi Summary:**
`a = 0` aur `b = 1` se start karke har step par `next = a + b` nikaalte hain aur values ko aage shift karte jaate hain.
