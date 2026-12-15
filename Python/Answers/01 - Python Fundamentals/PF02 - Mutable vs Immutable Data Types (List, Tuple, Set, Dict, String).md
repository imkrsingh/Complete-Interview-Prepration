# PF02. Mutable vs Immutable Data Types (List, Tuple, Set, Dict, String)

**Interview Answer (Simple):**
In Python, an **immutable** object cannot be modified after it is created—any operation that appears to change it actually creates a new object at a new memory address. Examples include `int`, `float`, `bool`, `str`, `tuple`, and `frozenset`. A **mutable** object, such as `list`, `dict`, `set`, or `bytearray`, allows in-place modification of its contents without changing its identity (`id()`). Understanding this distinction is crucial because only immutable (hashable) objects can be used as dictionary keys or set elements, and mutability affects how variables behave when passed to functions.

**Key Points:**
- **Immutable Types:** `int`, `float`, `str`, `tuple`, `frozenset`, `bytes`. Reassigning or concatenating creates a new object (`id()` changes).
- **Mutable Types:** `list`, `dict`, `set`, `bytearray`, custom class instances. In-place methods like `.append()` or `d[k] = v` keep the same `id()`.
- **Nuance with Tuples:** A `tuple` itself is immutable (you cannot add/remove elements), but if it contains a mutable object like a `list`, that inner `list` can still be mutated.
- **Hashability:** Immutable types with immutable contents are hashable (`hash()`), making them valid `dict` keys and `set` members.

**Example:**
```python
# Immutable: string creates a new object on modification
s = "hello"
print(id(s))
s += " world"
print(id(s))  # Different id()

# Mutable: list modifies in place
nums = [1, 2, 3]
print(id(nums))
nums.append(4)
print(id(nums))  # Same id()

# Tuple containing a mutable list
t = (1, [2, 3])
t[1].append(4)   # Allowed! Inner list is mutable
print(t)         # (1, [2, 3, 4])
# hash(t)        # TypeError: unhashable type: 'list'
```

**Hindi Summary:**
Immutable types (`str`, `tuple`, `int`) banne ke baad change nahi ho sakte—unhe modify karne par naya object banta hai. Mutable types (`list`, `dict`, `set`) same memory location par in-place change ho sakte hain, aur sirf immutable (hashable) objects hi dictionary keys ya set elements ban sakte hain.
