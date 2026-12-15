# PF09. Pass by Object Reference (Call by Value vs Reference) and Python 2 vs 3

**Interview Answer (Simple):**
Python is neither strictly "call by value" nor "call by reference"—it uses **pass by object reference** (also called **call by sharing**). When you pass a variable to a function, Python passes a reference to the same object in memory. Whether the caller sees changes depends on **mutability**: mutating a mutable object (like a `list` or `dict`) inside the function affects the caller's object, whereas reassigning the parameter name or modifying an immutable object (like `int`, `str`, or `tuple`) creates a new object locally and leaves the caller's variable unchanged. As for **Python 2 vs Python 3**, Python 2 reached end-of-life in 2020; Python 3 introduced breaking but cleaner changes like `print()` as a function, true division (`/` vs `//`), Unicode (`str`) by default, `range()` returning a lazy iterator instead of a list, and `async`/`await` syntax.

**Key Points:**
- **Pass by Object Reference:** Function parameters become new local names bound to the exact same object (`id()` is identical initially).
- **Mutable Arguments:** In-place operations (`list.append()`, `dict.update()`) mutate the shared object, so the caller sees the change.
- **Immutable Arguments & Reassignment:** Operations on `int`, `str`, or `tuple` create a new object, and `param = ...` only rebinds the local name, leaving the caller unaffected.
- **Default Mutable Argument Trap:** Default values are evaluated once at function definition time (`def f(x=[]):`), so mutating a mutable default persists across calls—always use `None` instead.
- **Python 2 vs Python 3 Key Differences:**
  - `print` is a statement in Py2 vs `print()` function in Py3.
  - Strings are ASCII `str` / `unicode` in Py2 vs UTF-8 Unicode `str` and `bytes` in Py3.
  - Integer division `5 / 2` gives `2` in Py2 vs `2.5` in Py3 (`//` for floor division).
  - `xrange()` vs `range()` (Py3 `range` is lazy), and `dict.keys()`/`map()`/`filter()` return views/iterators in Py3 instead of lists.

**Example:**
```python
# 1. Pass by object reference: mutable vs immutable
def modify(num, items):
    num += 10               # Creates new int; caller's num is unchanged
    items.append(4)         # Mutates shared list in place; caller sees it

x = 5
lst = [1, 2, 3]
modify(x, lst)
print(x, lst)               # 5 [1, 2, 3, 4]

# 2. Reassigning a mutable parameter only rebinds the local name
def rebind(items):
    items = [99, 100]       # New list bound only to local 'items'

rebind(lst)
print(lst)                  # [1, 2, 3, 4] (unchanged)

# 3. Safe default argument pattern
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket

# 4. Python 3 behaviors (vs Python 2)
print(5 / 2, 5 // 2)        # 2.5 2 (Py2: 5 / 2 was 2)
print(type("hello"))        # <class 'str'> (Unicode by default)
print(type(b"hello"))       # <class 'bytes'>
```

**Hindi Summary:**
Python **pass by object reference** use karta hai—function ko object ka reference milta hai. Agar object mutable hai (`list`, `dict`) aur aap usko in-place change karte ho toh bahar bhi change dikhega, lekin immutable object (`int`, `str`) ya parameter ko reassign karne par sirf local reference badalta hai. Python 3 mein `print()` function hai, strings by default Unicode hoti hain, `5 / 2` float `2.5` deta hai, aur `range()` lazy iterator return karta hai.