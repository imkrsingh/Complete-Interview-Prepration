# DH03. Merge K Sorted Lists and Find Median from Data Stream

**Interview Answer (Simple):**
- **Merge K Sorted Lists:** Push the head of each of the $k$ lists into a **Min-Heap** (keyed by `node.val`). Pop the smallest node, attach it to `tail`, and if `node.next` exists, push `node.next` into the heap—running in **$O(N \log k)$** ($N$ = total nodes).
- **Find Median from Data Stream:** Maintain **two heaps**: a **Max-Heap (`left`)** for the smaller half of numbers and a **Min-Heap (`right`)** for the larger half. Balance their sizes so `left.size === right.size` or `left.size === right.size + 1`. `addNum()` is **$O(\log n)$** and `findMedian()` is **$O(1)$**!

**Key Points:**
- **Two-Heap Median:** If `left.size === right.size`, median is `(left.top + right.top) / 2`; else `left.top`.
- **Merge K Alternative:** Divide & Conquer (pairwise merge like Merge Sort) also achieves $O(N \log k)$ with $O(1)$ extra heap space.

**Example:**
```text
Stream: [1, 5, 2, 10]
Left (Max-Heap): [2, 1]   |   Right (Min-Heap): [5, 10]
Median = (2 + 5) / 2 = 3.5 in O(1)!
```

**Hindi Summary:**
Merge K Sorted Lists mein $k$ heads ko Min-Heap mein daalte hain ($O(N \log k)$). Median from Data Stream mein **Max-Heap (left half) + Min-Heap (right half)** balance karke $O(1)$ mein median milta hai.
