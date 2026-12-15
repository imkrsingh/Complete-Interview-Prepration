# PF12. Stack, Queue (deque), Heap (heapq) and array Module in Python

**Interview Answer (Simple):**
Python doesn't have separate `Stack` or `Queue` keywords, so you build them using built-in structures: use a `list` (or `collections.deque`) for a **LIFO Stack** (`append`/`pop` in $O(1)$), and **`collections.deque`** for a **FIFO Queue** (`append`/`popleft` in $O(1)$—never `list.pop(0)` which is $O(n)$). For **Priority Queues / Top-K** problems, use **`heapq`** (a min-heap with $O(\log n)$ push/pop). For compact, single-type numeric arrays, Python also has the built-in `array.array` module, though NumPy is preferred for heavy math.

**Key Points:**
- **Stack (LIFO):** `stack.append(x)` and `stack.pop()` — $O(1)$ at the end of a `list`.
- **Queue (FIFO):** `collections.deque` gives $O(1)$ `append()` and `popleft()`, plus `maxlen` for bounded buffers.
- **Heap (`heapq`):** Min-heap by default (`heapq.heappush`, `heapq.heappop`, `heapq.nlargest`, `heapq.nsmallest`); negate numbers (`-x`) for a max-heap.
- **`array.array` vs `list`:** `array('i', [1, 2, 3])` stores homogeneous C-typed values using less memory than a `list` of Python object pointers.

**Example:**
```python
from collections import deque
import heapq
from array import array

# 1. Stack (LIFO)
stack = []
stack.append("a"); stack.append("b")
print(stack.pop())  # "b"

# 2. Queue (FIFO) with deque
q = deque(["job1", "job2"])
q.append("job3")
print(q.popleft())  # "job1" (O(1))

# 3. Min-Heap (Priority Queue)
heap = [5, 1, 3]
heapq.heapify(heap)
heapq.heappush(heap, 2)
print(heapq.heappop(heap))  # 1

# 4. Compact typed array
arr = array("i", [10, 20, 30])
arr.append(40)
print(arr.tolist())  # [10, 20, 30, 40]
```

**Hindi Summary:**
Stack (LIFO) ke liye `list` (`append`/`pop`), Queue (FIFO) ke liye `collections.deque` (`append`/`popleft` $O(1)$), aur Priority Queue ke liye `heapq` (min-heap) use karte hain. `array.array` single-type numbers ko kam memory mein store karta hai.