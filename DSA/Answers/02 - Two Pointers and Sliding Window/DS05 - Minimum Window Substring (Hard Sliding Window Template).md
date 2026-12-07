# DS05. Minimum Window Substring (Hard Sliding Window Template)

**Interview Answer (Simple):**
Given strings `s` and `t`, find the shortest substring of `s` containing all characters of `t` (with frequencies).
1. Build a `need` frequency map of `t` and set `required = need.size`.
2. Expand `r`, updating `window` counts; whenever `window.get(c) === need.get(c)`, increment `have++`.
3. Once `have === required` (valid window!), **shrink `l`** while `have === required` to record the minimum length—stopping as soon as removing `s[l]` breaks `have < required`.

**Key Points:**
- **Complexity:** $O(|s| + |t|)$ time, $O(|t|)$ space—each character enters and leaves the window at most once.
- **Template Reusability:** This exact `need / have` template also solves *Permutation in String* and *Find All Anagrams in a String*.

**Example:**
```js
function minWindow(s, t) {
  const need = new Map();
  for (const c of t) need.set(c, (need.get(c) || 0) + 1);
  let have = 0, req = need.size, l = 0, res = [0, Infinity];
  const win = new Map();
  for (let r = 0; r < s.length; r++) {
    const c = s[r];
    win.set(c, (win.get(c) || 0) + 1);
    if (need.has(c) && win.get(c) === need.get(c)) have++;
    while (have === req) {
      if (r - l + 1 < res[1] - res[0]) res = [l, r + 1];
      const lc = s[l++];
      win.set(lc, win.get(lc) - 1);
      if (need.has(lc) && win.get(lc) < need.get(lc)) have--;
    }
  }
  return res[1] === Infinity ? "" : s.slice(res[0], res[1]);
}
```

**Hindi Summary:**
Minimum Window Substring mein `need` map aur `have === required` counter use karte hain: jab saare required chars window mein aa jayein, tab `l` ko shrink karke shortest valid substring nikalte hain ($O(n)$).
