# PF03. is vs == (Identity vs Equality) and Interning

**Interview Answer (Simple):**
In Python, `==` checks **value equality** (whether two objects have the same data, calling `__eq__`), whereas `is` checks **object identity** (whether two variables point to the exact same object in memory, i.e., `id(a) == id(b)`). Because CPython optimizes memory by **interning** small integers (typically `-5` to `256`) and certain short or identifier-like strings, `is` can sometimes return `True` for two separately created literals—which is an implementation detail you should never rely on. As a best practice, always use `==` for comparing values and reserve `is` for singletons like `None`, `True`, and `False`.

**Key Points:**
- **`==` (Equality):** Compares values using `__eq__()`. Two distinct objects with the same contents return `True`.
- **`is` (Identity):** Compares memory addresses (`id(a) == id(b)`). Faster than `==` because it is a single pointer comparison.
- **Small Integer Caching:** CPython pre-allocates integers from `-5` to `256` at startup, so `a = 256; b = 256; a is b` is `True`, whereas outside that range at runtime it is typically `False`.
- **String Interning:** Identifier-like strings (and compile-time constants) are often interned automatically; you can force interning with `sys.intern()`.
- **Rule of Thumb:** Use `x is None` / `x is not None`, never `x == None` (custom classes can override `__eq__`).

**Example:**
```python
import sys

# Value equality vs Identity
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)  # True (same values)
print(a is b)  # False (different objects in memory)

# Small integer caching (-5 to 256)
x, y = 256, 256
print(x is y)  # True

p = int("1000")
q = int("1000")
print(p == q)  # True
print(p is q)  # False (outside cached range, created dynamically)

# Explicit string interning
s1 = sys.intern("hello_world_long_string")
s2 = sys.intern("hello_world_long_string")
print(s1 is s2)  # True

# Always use 'is' for None
val = None
print(val is None)  # True
```

**Hindi Summary:**
`==` do objects ki **value** compare karta hai, jabki `is` check karta hai ki dono variables **same memory object** ko point kar rahe hain ya nahi (`id()`). CPython `-5` se `256` tak ke integers aur kuch strings ko intern (cache) karta hai, isliye value comparison ke liye hamesha `==` aur `None` check karne ke liye `is None` use karein.
