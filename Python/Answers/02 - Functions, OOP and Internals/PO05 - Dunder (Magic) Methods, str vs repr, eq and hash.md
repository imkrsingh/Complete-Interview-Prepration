# PO05. Dunder (Magic) Methods, __str__ vs __repr__, __eq__ and __hash__

**Interview Answer (Simple):**
Dunder (double-underscore) methods let custom classes integrate with Python's built-in syntax and operations like `print()`, `len()`, `==`, `+`, and `with`. `__repr__` is meant for developers and debugging—it should be unambiguous and ideally look like valid Python code—while `__str__` is meant for end users and readable display (`str()` falls back to `__repr__` if `__str__` is missing). `__eq__` defines value equality for `==`; however, if you override `__eq__` on a class, Python automatically sets `__hash__ = None` (making instances unhashable) unless you also implement `__hash__` consistently.

**Key Points:**
- **`__repr__` vs `__str__`:** `repr(obj)` / interactive shell / containers like `[obj]` use `__repr__`; `print(obj)` / `str(obj)` / f-strings use `__str__` (falling back to `__repr__`).
- **Equality vs Identity:** `==` calls `__eq__` (value equality), while `is` checks memory identity (`id(a) == id(b)`). Return `NotImplemented` in `__eq__` for unsupported types.
- **The `__eq__` & `__hash__` contract:** Equal objects (`a == b`) *must* have the same hash (`hash(a) == hash(b)`). Only hash immutable attributes, or keep mutable objects unhashable (`__hash__ = None`).
- **Other common dunders:** `__len__`, `__getitem__`, `__call__` (makes an instance callable like a function), `__lt__`, `__add__`.

**Example:**
```python
class Point:
    def __init__(self, x: int, y: int):
        self.x = x
        self.y = y

    def __repr__(self) -> str:
        return f"Point(x={self.x}, y={self.y})"

    def __str__(self) -> str:
        return f"({self.x}, {self.y})"

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Point):
            return NotImplemented
        return (self.x, self.y) == (other.x, other.y)

    def __hash__(self) -> int:
        return hash((self.x, self.y))


p1, p2 = Point(1, 2), Point(1, 2)
print(str(p1))       # (1, 2)
print(repr(p1))      # Point(x=1, y=2)
print(p1 == p2)      # True
print({p1, p2})      # {Point(x=1, y=2)} -> works in sets/dicts because __hash__ is defined
```

**Hindi Summary:**
Dunder methods (jaise `__len__`, `__eq__`, `__call__`) custom classes ko Python ke built-in operators aur functions ke saath kaam karne dete hain. `__str__` user-friendly output ke liye hota hai aur `__repr__` developer debugging ke liye (agar `__str__` na ho toh `__repr__` fallback hota hai). Agar aap `__eq__` override karte ho, toh Python class ko unhashable bana deta hai—`set` ya `dict` key banane ke liye `__hash__` bhi implement karna padta hai taaki `a == b` par `hash(a) == hash(b)` rahe.
