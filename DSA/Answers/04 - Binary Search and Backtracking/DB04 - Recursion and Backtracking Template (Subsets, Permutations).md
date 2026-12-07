# DB04. Recursion and Backtracking Template (Subsets, Permutations)

**Interview Answer (Simple):**
**Backtracking** explores all possible choices as a decision tree using **Choose -> Explore -> Unchoose (Undo)**:
- **Subsets ($O(n \cdot 2^n)$):** At each index `i`, either include `nums[i]` (recurse `i + 1`, then `pop()`) or skip it.
- **Permutations ($O(n \cdot n!)$):** Loop `0..n-1`; if `!used[i]`, mark `used[i] = true`, push `nums[i]`, recurse, then unmark `used[i] = false` and `pop()`.

**Key Points:**
- **Always Copy (`[...path]`):** Push a shallow copy `[...path]` into `res`, never `path` directly (otherwise all entries end up empty after backtracking!).
- **Handling Duplicates (Subsets II / Permutations II):** Sort the input first, then skip `if (i > start && nums[i] === nums[i - 1]) continue`.

**Example:**
```js
function subsets(nums) {
  const res = [], path = [];
  function dfs(start) {
    res.push([...path]);
    for (let i = start; i < nums.length; i++) {
      path.push(nums[i]);   // Choose
      dfs(i + 1);           // Explore
      path.pop();           // Unchoose
    }
  }
  dfs(0);
  return res;
}
```

**Hindi Summary:**
Backtracking ka 3-step template: **Choose (`push`) -> Explore (`dfs`) -> Unchoose (`pop`)**. Result mein hamesha `[...path]` copy push karein, aur duplicates avoid karne ke liye pehle sort karke same adjacent elements skip karein.
