# JP16. Check Palindrome String

**Interview Answer (Simple):**
Compare characters from the start and end moving inward using two pointers (`left` and `right`), or reverse the string and compare with the original.

**Code:**
```javascript
function isPalindrome(str) {
  let left = 0;
  let right = str.length - 1;

  while (left < right) {
    if (str[left] !== str[right]) {
      return false;
    }
    left++;
    right--;
  }
  return true;
}

console.log(isPalindrome("madam")); // true
console.log(isPalindrome("hello")); // false
```

**Hindi Summary:**
Do pointers (`left = 0`, `right = length - 1`) se start aur end ke characters compare karte hain; agar kahin mismatch mile toh `false`, warna `true`.
