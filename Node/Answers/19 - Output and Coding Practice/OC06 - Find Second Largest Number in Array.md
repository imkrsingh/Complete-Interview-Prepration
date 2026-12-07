# OC6. Find Second Largest Number in Array

**Interview Answer (Simple):**
Track two variables—`first` and `second` initialized to `-Infinity`—in a single O(n) pass instead of sorting (which costs O(n log n)). Update `second` when a number is strictly between `second` and `first` so duplicates of the maximum are ignored.

**Key Points:**
- Single pass is O(n) time and O(1) space; sorting is slower at O(n log n).
- Guard `num > second && num < first` handles duplicate max values like `[10, 10, 5]`.
- Return `null` if the array has fewer than 2 distinct numbers.

**Example:**
```js
function secondLargest(arr) {
  let first = -Infinity, second = -Infinity;
  for (const num of arr) {
    if (num > first) {
      second = first;
      first = num;
    } else if (num > second && num < first) {
      second = num;
    }
  }
  return second === -Infinity ? null : second;
}

console.log(secondLargest([10, 5, 20, 20, 8])); // 10
```

**Hindi Summary:**
Sorting ki jagah ek hi loop mein `first` aur `second` variable track karne se O(n) time mein answer mil jata hai. Duplicate max values ko ignore karne ke liye `num < first` condition lagana zaroori hai.
