# DH04. Task Scheduler and K Closest Points to Origin

**Interview Answer (Simple):**
- **Task Scheduler (with cooldown `n`):** Always run the **most frequent remaining task** first using a **Max-Heap** + a **Cooldown Queue** (`[count, availableAtTime]`). Or use the $O(N)$ math formula: `Math.max(tasks.length, (maxFreq - 1) * (n + 1) + countOfMaxFreqTasks)`.
- **K Closest Points to Origin (`x^2 + y^2`):** Maintain a **Max-Heap of size $k$** storing `[distSq, point]`; whenever size $> k$, pop the farthest point—leaving the $k$ closest in **$O(n \log k)$**.

**Key Points:**
- **Avoid `Math.sqrt()`:** Compare `x*x + y*y` directly to avoid floating-point overhead.
- **Greedy + Heap:** Task Scheduler shows how combining a Max-Heap with a cooldown queue handles scheduling constraints cleanly.

**Example:**
```js
// K Closest Points (O(n log n) sort vs O(n log k) Max-Heap)
points.sort((a, b) => (a[0]**2 + a[1]**2) - (b[0]**2 + b[1]**2)).slice(0, k);
```

**Hindi Summary:**
Task Scheduler mein sabse frequent task pehle chalane ke liye **Max-Heap + Cooldown Queue** use karte hain. K Closest Points mein `x*x + y*y` par size-$k$ ka Max-Heap lagate hain ($O(n \log k)$).
