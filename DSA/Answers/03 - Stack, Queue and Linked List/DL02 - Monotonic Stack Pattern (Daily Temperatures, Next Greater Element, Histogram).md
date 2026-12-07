# DL02. Monotonic Stack Pattern (Daily Temperatures, Next Greater Element, Histogram)

**Interview Answer (Simple):**
A **Monotonic Stack** keeps elements in strictly increasing or decreasing order. Whenever a new element breaks that order, you `pop()` elements from the stack and immediately record their answer—turning $O(n^2)$ "find next greater/smaller" problems into **$O(n)$** because every index is pushed and popped at most once!
- **Daily Temperatures:** Maintain a decreasing stack of **indices**; when `temps[i] > temps[stack.at(-1)]`, pop `idx` and set `ans[idx] = i - idx`.
- **Largest Rectangle in Histogram:** Maintain an increasing stack of `[index, height]`; when a shorter bar arrives, pop taller bars and compute `height * width`.

**Key Points:**
- **Store Indices, Not Values:** Storing indices lets you calculate distances (`i - idx`) and look up values easily.
- **Complexity:** **$O(n)$ time** and **$O(n)$ space**.

**Example:**
```js
function dailyTemperatures(temps) {
  const ans = new Array(temps.length).fill(0), st = [];
  for (let i = 0; i < temps.length; i++) {
    while (st.length && temps[i] > temps[st[st.length - 1]]) {
      const idx = st.pop();
      ans[idx] = i - idx;
    }
    st.push(i);
  }
  return ans;
}
```

**Hindi Summary:**
Next Greater / Smaller element wale questions mein **Monotonic Stack** lagate hain. Stack mein indices store karte hain aur jab bada element aata hai, pop karke answer fill kar dete hain ($O(n)$).
