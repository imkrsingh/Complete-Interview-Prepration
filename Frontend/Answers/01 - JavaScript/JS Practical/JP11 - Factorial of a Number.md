# JP11. Factorial of a Number

**Interview Answer (Simple):**
Initialize `result = 1`, loop from `1` to `n`, and multiply `result` by `i` in each iteration.

**Code:**
```javascript
function factorial(n) {
  let result = 1;
  for (let i = 1; i <= n; i++) {
    result = result * i;
  }
  return result;
}

console.log(factorial(5)); // 120
```

**Hindi Summary:**
`result = 1` lekar `1` se `n` tak loop chalate hain aur har step par `result = result * i` multiply karte hain.
