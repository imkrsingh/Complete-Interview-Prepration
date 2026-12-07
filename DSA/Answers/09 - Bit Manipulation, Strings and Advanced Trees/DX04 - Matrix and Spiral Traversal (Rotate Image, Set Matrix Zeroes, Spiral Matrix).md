# DX04. Matrix and Spiral Traversal (Rotate Image, Set Matrix Zeroes, Spiral Matrix)

**Interview Answer (Simple):**
2D Matrix problems test in-place index manipulation (**$O(m \cdot n)$ time, $O(1)$ space**):
- **Rotate Image (90° Clockwise in-place):** Step 1: **Transpose** (`swap(m[i][j], m[j][i])` for `j > i`). Step 2: **Reverse each row**.
- **Set Matrix Zeroes ($O(1)$ space):** Instead of extra `rowSet`/`colSet`, use **row 0 and col 0** of the matrix itself as markers (plus one `col0` boolean for overlap at `(0,0)`).
- **Spiral Matrix:** Maintain 4 shrinking boundaries (`top`, `bottom`, `left`, `right`) and walk `right -> down -> left -> up` checking boundaries.

**Key Points:**
- **90° Counter-Clockwise:** Reverse each row first, then Transpose (or Transpose then reverse columns).
- **Always check `top <= bottom && left <= right`** before walking left/up in Spiral Matrix to avoid duplicating the middle row/column.

**Example:**
```js
function rotate(m) {
  const n = m.length;
  for (let i = 0; i < n; i++)
    for (let j = i + 1; j < n; j++) [m[i][j], m[j][i]] = [m[j][i], m[i][j]];
  for (const row of m) row.reverse();
}
```

**Hindi Summary:**
Matrix 90° clockwise rotate karne ke liye **Transpose + Row Reverse** karte hain ($O(1)$ space). Set Matrix Zeroes mein first row/col ko hi marker banate hain, aur Spiral Matrix mein 4 shrinking boundaries use karte hain.
