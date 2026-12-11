# JP39. Sort Array of Objects by Property

**Interview Answer (Simple):**
Use `[...arr].sort()` (copying first so the original array isn't mutated) with a comparator that compares `a[key]` and `b[key]` (using subtraction for numbers or `localeCompare` for strings).

**Code:**
```javascript
function sortBy(arr, key) {
  return [...arr].sort((a, b) => {
    if (typeof a[key] === "string") {
      return a[key].localeCompare(b[key]);
    }
    return a[key] - b[key];
  });
}

const users = [
  { name: "Zoya", age: 28 },
  { name: "Aman", age: 22 },
];
console.log(sortBy(users, "age"));  // Aman (22), Zoya (28)
console.log(sortBy(users, "name")); // Aman (22), Zoya (28)
```

**Hindi Summary:**
`[...arr]` se copy banakar `.sort()` mein property ke type ke hisaab se string ke liye `localeCompare()` aur numbers ke liye `a[key] - b[key]` use karte hain.
