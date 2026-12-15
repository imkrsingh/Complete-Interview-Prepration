# PP13. Python Built-in Utilities (functools, itertools, dir, help, ord, chr)

**Interview Answer (Simple):**
Python's standard library provides powerful built-in utilities for functional programming, lazy iteration, introspection, and character encoding. **`functools`** offers higher-order tools like `@lru_cache` (memoization), `partial` (pre-filling function arguments), `reduce`, and `@wraps` (preserving metadata in decorators). **`itertools`** provides memory-efficient lazy iterators such as `chain`, `islice`, `groupby`, `product`, `permutations`, and `combinations`. For introspection and text encoding, **`dir()`** lists an object's attributes/methods, **`help()`** displays docstrings, **`ord()`** converts a single character to its Unicode code point, and **`chr()`** converts a code point back to a character.

**Key Points:**
- **`functools` Essentials:** `@lru_cache(maxsize=128)` (or `@cache`) speeds up repeated pure calls; `partial(fn, arg)` freezes arguments; `@wraps(func)` keeps `__name__` and `__doc__` intact in custom decorators.
- **`itertools` Essentials:** Lazy O(1)-memory iterators—`chain()` flattens iterables, `islice()` slices generators without converting to a `list`, and `groupby()` groups consecutive equal keys (sort first!).
- **Introspection (`dir`, `help`):** `dir(obj)` inspects available attributes and dunder methods; `help(obj)` prints formatted documentation from docstrings.
- **Unicode (`ord`, `chr`):** `ord('A') == 65` and `chr(65) == 'A'`—commonly used in Caesar ciphers, ASCII range checks, and character-offset problems.

**Example:**
```python
from functools import lru_cache, partial, wraps
from itertools import chain, islice, combinations

# 1. functools: lru_cache + partial + wraps
@lru_cache(maxsize=128)
def fib(n: int) -> int:
    return n if n < 2 else fib(n - 1) + fib(n - 2)

def power(base: int, exp: int) -> int:
    return base ** exp

square = partial(power, exp=2)

def trace(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

# 2. itertools: lazy chaining, slicing, and combinations
merged = list(islice(chain([1, 2], [3, 4, 5]), 4))
pairs = list(combinations(["A", "B", "C"], 2))

# 3. ord & chr: Unicode code point conversion
shifted = "".join(chr(ord(ch) + 1) for ch in "abc")

# 4. dir: inspect non-dunder methods on str
str_methods = [m for m in dir("") if not m.startswith("_")][:4]

print("fib(10):", fib(10), "| square(5):", square(5))
print("merged:", merged, "| pairs:", pairs)
print("shifted:", shifted, "| str methods sample:", str_methods)
# Output:
# fib(10): 55 | square(5): 25
# merged: [1, 2, 3, 4] | pairs: [('A', 'B'), ('A', 'C'), ('B', 'C')]
# shifted: bcd | str methods sample: ['capitalize', 'casefold', 'center', 'count']
```

**Hindi Summary:**
Python ke built-in utilities code ko clean aur fast banate hain: **`functools`** mein `@lru_cache` (memoization), `partial` (arguments fix karna), aur `@wraps` (decorators ke liye) aate hain. **`itertools`** memory-efficient lazy iterators deta hai jaise `chain`, `islice`, aur `combinations`. Debugging/introspection ke liye **`dir()`** aur **`help()`** use hote hain, jabki **`ord()`** character ko Unicode number mein aur **`chr()`** number ko wapas character mein convert karta hai.
