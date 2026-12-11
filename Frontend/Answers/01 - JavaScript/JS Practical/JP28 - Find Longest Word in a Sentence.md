# JP28. Find Longest Word in a Sentence

**Interview Answer (Simple):**
Split the sentence into words using `split(" ")`, track `longest = ""`, and update `longest` whenever `word.length > longest.length`.

**Code:**
```javascript
function findLongestWord(str) {
  let words = str.split(" ");
  let longest = "";

  for (let word of words) {
    if (word.length > longest.length) {
      longest = word;
    }
  }
  return longest;
}

console.log(findLongestWord("I am learning JavaScript interviews")); // "JavaScript"
```

**Hindi Summary:**
Sentence ko `" "` se `split()` karke loop chalate hain aur jis word ki `length` sabse zyada ho use `longest` mein store kar lete hain.
