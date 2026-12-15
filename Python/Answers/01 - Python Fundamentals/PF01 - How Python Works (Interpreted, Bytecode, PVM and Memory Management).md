# PF01. How Python Works (Interpreted, Bytecode, PVM and Memory Management)

**Interview Answer (Simple):**
Python is an interpreted, high-level language, but under the hood it first compiles your `.py` source code into platform-independent bytecode (`.pyc` files cached in `__pycache__`). This bytecode is then executed instruction by instruction by the Python Virtual Machine (PVM), which is the runtime engine of CPython. For memory management, Python uses a private heap managed by the Python Memory Manager, combining automatic reference counting with a cyclic garbage collector to reclaim unused objects.

**Key Points:**
- **Compilation to Bytecode:** Source code (`.py`) is parsed and compiled into bytecode (`.pyc`), which is a lower-level, platform-independent representation—not native machine code.
- **Python Virtual Machine (PVM):** The PVM is a loop that reads bytecode instructions and executes them using the underlying C runtime.
- **Reference Counting:** Every Python object stores a reference count (`sys.getrefcount`); when the count drops to zero, the memory is immediately freed.
- **Cyclic Garbage Collector (GC):** Reference counting cannot free reference cycles (e.g., `a -> b -> a`), so Python's `gc` module periodically detects and collects unreachable cycles using generational collection (generations 0, 1, 2).
- **Private Heap & Arenas:** All objects live in a private heap allocated via `pymalloc` (which groups small objects into arenas, pools, and blocks for speed).

**Example:**
```python
import dis
import sys
import gc

def add(a, b):
    return a + b

# 1. Inspect bytecode executed by the PVM
dis.dis(add)
# Output shows LOAD_FAST, BINARY_OP (+), RETURN_VALUE

# 2. Reference counting demo
x = [1, 2, 3]
print(sys.getrefcount(x))  # 2 (x + argument to getrefcount)
y = x
print(sys.getrefcount(x))  # 3
del y
print(sys.getrefcount(x))  # 2

# 3. Cyclic reference collected by GC
class Node:
    def __init__(self):
        self.ref = None

a, b = Node(), Node()
a.ref, b.ref = b, a
del a, b
collected = gc.collect()
print(f"Collected unreachable objects: {collected}")
```

**Hindi Summary:**
Python pehle `.py` code ko bytecode (`.pyc`) mein compile karta hai, aur phir PVM (Python Virtual Machine) us bytecode ko line-by-line execute karta hai. Memory management ke liye Python private heap use karta hai jisme primary cleanup **reference counting** se hota hai, aur circular references ko **generational garbage collector** clean karta hai.
