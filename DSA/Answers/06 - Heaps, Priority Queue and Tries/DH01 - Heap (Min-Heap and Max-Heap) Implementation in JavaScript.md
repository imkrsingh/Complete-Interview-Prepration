# DH01. Heap (Min-Heap and Max-Heap) Implementation in JavaScript

**Interview Answer (Simple):**
A **Heap (Priority Queue)** is a complete binary tree stored cleanly inside a flat array: for index `i`, `parent = (i - 1) >> 1`, `left = 2*i + 1`, `right = 2*i + 2`. A **Min-Heap** keeps the smallest element at index `0` (`peek()` in **$O(1)$**), with `push()` (bubble up) and `pop()` (swap root with last, pop, bubble down) both in **$O(\log n)$**. JavaScript doesn't have a built-in `PriorityQueue`, so knowing this 25-line `MinHeap` class is essential for JS interviews!

**Key Points:**
- **Complexity:** `peek()` $O(1)$, `push()` $O(\log n)$, `pop()` $O(\log n)$, Heapify array $O(n)$.
- **Max-Heap Trick:** Either pass a comparator `(a, b) => b - a` or negate numbers (`-val`) into a Min-Heap.

**Example:**
```js
class MinHeap {
  constructor() { this.h = []; }
  push(x) {
    this.h.push(x);
    let i = this.h.length - 1;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.h[p] <= this.h[i]) break;
      [this.h[p], this.h[i]] = [this.h[i], this.h[p]];
      i = p;
    }
  }
  pop() {
    if (this.h.length <= 1) return this.h.pop();
    const top = this.h[0];
    this.h[0] = this.h.pop();
    let i = 0, n = this.h.length;
    while (true) {
      let s = i, l = 2 * i + 1, r = 2 * i + 2;
      if (l < n && this.h[l] < this.h[s]) s = l;
      if (r < n && this.h[r] < this.h[s]) s = r;
      if (s === i) break;
      [this.h[i], this.h[s]] = [this.h[s], this.h[i]];
      i = s;
    }
    return top;
  }
}
```

**Hindi Summary:**
JS mein built-in Heap nahi hota, isliye array-based `MinHeap` (`parent = (i-1)>>1`, `left = 2i+1`, `right = 2i+2`) aana zaroori hai. `peek` $O(1)$ aur `push`/`pop` $O(\log n)$ mein chalta hai.
