# DL01. Valid Parentheses, Min Stack and Evaluate Reverse Polish Notation

**Interview Answer (Simple):**
A **Stack (LIFO)** in JavaScript is just an array using `push()` and `pop()` ($O(1)$):
- **Valid Parentheses:** Push opening brackets; on a closing bracket, `pop()` and verify it matches via a `Map`. At the end, `stack.length === 0`.
- **Min Stack ($O(1)$ `getMin`):** Store `[value, currentMin]` pairs (or use a second `minStack`) so popping never loses the previous minimum.
- **Evaluate RPN (Postfix):** Push numbers; on an operator (`+ - * /`), pop `b` then `a` (`a op b`) and push the result.

**Key Points:**
- **Order Matters in RPN:** Pop `b` first, then `a`, and compute `a - b` or `Math.trunc(a / b)`.
- **Complexity:** All three run in **$O(n)$ time** and **$O(n)$ space**.

**Example:**
```js
function isValid(s) {
  const pair = { ")": "(", "]": "[", "}": "{" };
  const st = [];
  for (const ch of s) {
    if (!pair[ch]) st.push(ch);
    else if (st.pop() !== pair[ch]) return false;
  }
  return st.length === 0;
}
```

**Hindi Summary:**
JS mein Stack `push`/`pop` se $O(1)$ mein banta hai. Valid Parentheses mein matching brackets check karte hain, aur Min Stack mein har element ke saath `currentMin` store karke $O(1)$ `getMin()` milta hai.
