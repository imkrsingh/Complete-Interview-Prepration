# JP19. Check Prime Number

**Interview Answer (Simple):**
Numbers less than `2` are not prime. Loop `i` from `2` up to `Math.sqrt(n)`; if `n % i === 0`, return `false`, otherwise `true`.

**Code:**
```javascript
function isPrime(n) {
  if (n < 2) return false;

  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) {
      return false;
    }
  }
  return true;
}

console.log(isPrime(7));  // true
console.log(isPrime(10)); // false
```

**Hindi Summary:**
Agar number `< 2` ho toh prime nahi hota. `2` se `Math.sqrt(n)` tak loop chalakar check karte hain; kisi se bhi divide ho jaaye toh `false`, warna `true`.
