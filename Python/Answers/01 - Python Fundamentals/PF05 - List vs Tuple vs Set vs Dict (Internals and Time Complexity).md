# PF05. List vs Tuple vs Set vs Dict (Internals and Time Complexity)

**Interview Answer (Simple):**
`list` and `tuple` are ordered sequences backed by contiguous arrays of object pointers—`list` is dynamic and mutable (over-allocating capacity for amortized O(1) `.append()`), while `tuple` is fixed-size and immutable, making it slightly smaller in memory and faster to iterate. `set` and `dict` are implemented as hash tables, giving O(1) average-case lookup, insertion, and deletion, with `dict` preserving insertion order since Python 3.7 using a compact two-array design. Choose `list` for ordered mutable collections, `tuple` for fixed records/dict keys, `set` for uniqueness and fast membership tests, and `dict` for key-value mappings.

**Key Points:**
- **`list`:** Dynamic array. Index access O(1), `.append()`/`.pop()` from end O(1) amortized, insert/delete at front or middle O(n), `x in list` O(n).
- **`tuple`:** Fixed-size array. Index access O(1), `x in tuple` O(n). Lower memory overhead than `list` (no over-allocation) and hashable if elements are hashable.
- **`set`:** Hash table of keys (no values). Membership `x in set`, `add`, `remove` are O(1) average, O(n) worst-case (hash collisions). Unordered, unique, hashable elements only.
- **`dict`:** Compact hash table (Python 3.7+ preserves insertion order). Lookup, insert, delete by key are O(1) average, O(n) worst-case. Keys must be hashable.

**Example:**
```python
# Complexity & behavior comparison
lst = [10, 20, 30]        # O(1) index, O(n) search: 20 in lst
tpl = (10, 20, 30)        # Immutable, smaller memory footprint
st  = {10, 20, 30}        # O(1) avg membership: 20 in st
dct = {"a": 1, "b": 2}    # O(1) avg key lookup: dct["a"]

# Memory comparison (CPython 64-bit)
import sys
print("List size:", sys.getsizeof([1, 2, 3, 4]))
print("Tuple size:", sys.getsizeof((1, 2, 3, 4)))

# Dict preserves insertion order (Python 3.7+)
print(list(dct.keys()))  # ['a', 'b']
```

**Hindi Summary:**
`list` aur `tuple` array-based ordered sequences hain jahan index access O(1) aur search O(n) hota hai (`list` mutable hai, `tuple` immutable aur lighter hai). `set` aur `dict` hash tables par based hain isliye unme lookup, insert aur delete average O(1) hota hai, aur Python 3.7+ se `dict` insertion order bhi preserve karta hai.
