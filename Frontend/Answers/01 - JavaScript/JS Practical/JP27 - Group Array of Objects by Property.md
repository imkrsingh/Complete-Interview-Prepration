# JP27. Group Array of Objects by Property (`groupBy`)

**Interview Answer (Simple):**
Use `reduce()` (or a `for` loop) with an accumulator object `acc`. For each item, check `item[key]`; if that group key doesn't exist yet, initialize `acc[groupKey] = []`, then push the item.

**Code:**
```javascript
function groupBy(arr, key) {
  return arr.reduce((acc, item) => {
    const groupKey = item[key];
    if (!acc[groupKey]) {
      acc[groupKey] = [];
    }
    acc[groupKey].push(item);
    return acc;
  }, {});
}

const users = [
  { name: "Aman", role: "dev" },
  { name: "Riya", role: "qa" },
  { name: "Raj", role: "dev" },
];
console.log(groupBy(users, "role"));
// { dev: [{ name: "Aman", role: "dev" }, { name: "Raj", role: "dev" }], qa: [{ name: "Riya", role: "qa" }] }
```

**Hindi Summary:**
`reduce()` ki madad se har object ki `item[key]` value ko group key banate hain aur us array mein matching objects push karke grouped object return karte hain.
