# JP13. Leap Year Program

**Interview Answer (Simple):**
A year is a leap year if it is divisible by `400`, OR divisible by `4` and not divisible by `100`.

**Code:**
```javascript
function isLeapYear(year) {
  if ((year % 400 === 0) || (year % 4 === 0 && year % 100 !== 0)) {
    return true;
  }
  return false;
}

// Example
console.log(isLeapYear(2024)); // true
console.log(isLeapYear(2023)); // false
console.log(isLeapYear(2000)); // true
```

**Hindi Summary:**
Agar year `400` se divide ho, ya `4` se divide ho aur `100` se na ho, toh woh Leap Year hota hai.
