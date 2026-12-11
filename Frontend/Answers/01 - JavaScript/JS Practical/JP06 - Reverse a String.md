# JP06. Reverse a String

**Interview Answer (Simple):**
Loop backwards from `str.length - 1` down to `0` and append each character to an empty `reversed` string.

**Code:**
```javascript
let str = "hello";
let reversed = "";

for (let i = str.length - 1; i >= 0; i--) {
  reversed += str[i];
}

console.log(reversed); // olleh
```

**Hindi Summary:**
String ke last index (`str.length - 1`) se `0` tak ulta loop chalakar har character ko `reversed` string mein jodte jaate hain.
