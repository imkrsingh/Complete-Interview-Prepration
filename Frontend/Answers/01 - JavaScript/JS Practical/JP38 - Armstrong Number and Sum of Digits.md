# JP38. Armstrong Number & Sum of Digits

**Interview Answer (Simple):**
Extract each digit using `num % 10` and `Math.floor(num / 10)` in a `while` loop. For **Sum of Digits**, add each digit; for **Armstrong Number**, raise each digit to the power of the total digit count and compare with the original number.

**Code:**
```javascript
function isArmstrong(num) {
  let digits = String(num).length;
  let temp = num;
  let sum = 0;

  while (temp > 0) {
    let digit = temp % 10;
    sum += digit ** digits;
    temp = Math.floor(temp / 10);
  }
  return sum === num;
}

console.log(isArmstrong(153)); // true (1^3 + 5^3 + 3^3 = 153)
console.log(isArmstrong(123)); // false
```

**Hindi Summary:**
`while` loop mein `temp % 10` se last digit nikaal kar uski power (`digits` count) sum mein jodte hain aur `Math.floor(temp / 10)` se number chhota karte hain; agar `sum === num` ho toh Armstrong number hai.
