# DH02. Kth Largest Element and Top K Frequent (Heap vs QuickSelect)

**Interview Answer (Simple):**
When asked for the **Kth Largest** or **Top K** elements:
- **Min-Heap of size $k$ ($O(n \log k)$):** Push each number into a Min-Heap; whenever `heap.size > k`, `pop()` the smallest. After scanning all $n$ elements, the Min-Heap holds the $k$ largest, and `heap.peek()` is the **Kth Largest**!
- **QuickSelect ($O(n)$ average, $O(n^2)$ worst):** Partition like QuickSort around a random pivot; recurse only into the half containing index `n - k`.

**Key Points:**
- **Why Min-Heap for Kth *Largest*?** Because popping the *smallest* when size exceeds $k$ leaves the $k$ *largest* behind!
- **Top K Frequent:** Count frequencies in `Map`, then either use **Bucket Sort** ($O(n)$) or a **Min-Heap of size $k$** ($O(n \log k)$).

**Example:**
```text
Stream of 10M numbers, find Top 10:
Min-Heap of size 10 -> O(N log 10) time, O(10) memory! (Better than sorting 10M items)
```

**Hindi Summary:**
Kth Largest ke liye size-$k$ ka **Min-Heap** rakhte hain ($O(n \log k)$) — jab size $k$ se badhe toh chhota element pop kar dete hain, end mein top par Kth Largest bachta hai.
