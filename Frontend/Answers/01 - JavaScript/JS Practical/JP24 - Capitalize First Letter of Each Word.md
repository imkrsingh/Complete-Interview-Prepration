# JP24. Capitalize First Letter of Each Word

**Interview Answer (Simple):**
Split the sentence by space (`" "`), capitalize `word[0].toUpperCase() + word.slice(1)` for each word, and join them back with `" "`.

**Code:**
```javascript
function capitalizeWords(str) {
  let words = str.split(" ");
  let result = [];

  for (let word of words) {
    if (word.length > 0) {
      result.push(word[0].toUpperCase() + word.slice(1));
    }
  }
  return result.join(" ");
}

console.log(capitalizeWords("hello world javascript")); // "Hello World Javascript"
```

**Hindi Summary:**
String ko `" "` se `split()` karke har word ka pehla letter `toUpperCase()` aur baaki `slice(1)` se jodte hain, fir `join(" ")` se sentence bana dete hain.
