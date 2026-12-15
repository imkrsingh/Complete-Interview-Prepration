# PO08. Garbage Collection (Reference Counting, Cyclic GC) and __slots__

**Interview Answer (Simple):**
CPython manages memory primarily through **reference counting**: every object tracks how many references point to it, and the moment its count drops to zero, its memory is freed immediately. Because reference counting alone cannot free **reference cycles** (e.g., two objects referencing each other), Python also runs a **generational cyclic garbage collector** (`gc` module) across three generations (0, 1, 2) to detect and reclaim unreachable cycles. Defining `__slots__` on a class replaces the per-instance `__dict__` hash table with a fixed-size C-like attribute layout, significantly reducing memory usage and speeding up attribute access when creating millions of instances.

**Key Points:**
- **Reference counting:** Deterministic and immediate (`sys.getrefcount(obj)`), incremented on assignment/passing/container storage and decremented on `del` or scope exit.
- **Generational Cyclic GC:** Objects are grouped into Gen 0 (new), Gen 1, and Gen 2 (long-lived); surviving a collection promotes an object, focusing scans on short-lived objects.
- **Weak references (`weakref`):** Allow referencing an object without incrementing its reference count, useful for caches and avoiding cycles.
- **`__slots__` trade-offs:** Saves ~40–60% memory per instance by removing `__dict__` and `__weakref__`, prevents dynamic attribute addition at runtime, and must be redeclared in subclasses if needed.

**Example:**
```python
import gc
import sys


class Regular:
    def __init__(self, x, y):
        self.x = x
        self.y = y


class Slotted:
    __slots__ = ("x", "y")

    def __init__(self, x, y):
        self.x = x
        self.y = y


r = Regular(1, 2)
s = Slotted(1, 2)
print(hasattr(r, "__dict__"))  # True
print(hasattr(s, "__dict__"))  # False
print(sys.getsizeof(r.__dict__))  # Extra dict overhead per instance

# Reference cycle example reclaimed by cyclic GC
a, b = [], []
a.append(b)
b.append(a)
del a, b
collected = gc.collect()
print(f"Cyclic objects collected: {collected}")
```

**Hindi Summary:**
CPython memory management mein pehla layer **reference counting** hai—jaise hi kisi object ka refcount 0 hota hai, wo turant free ho jata hai. Reference cycles (jaise `a` aur `b` ek doosre ko point karein) ko clean karne ke liye Python **generational cyclic GC** (Gen 0, 1, 2) chalata hai. Class mein `__slots__` define karne se har object ka `__dict__` nahi banta, jisse memory kaafi bachti hai aur attribute lookup fast hota hai.
