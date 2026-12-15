# PB09. Tuples and Sets in Depth (Unpacking and Set Operations)

**Interview Answer (Simple):**
A tuple is an ordered collection like a list, written with parentheses `()`, but it is immutable—once created, its items cannot be changed, making it safe for fixed data and great for unpacking values into variables. A set is an unordered collection written with curly braces `{}` that automatically removes all duplicate values and supports fast membership checks and mathematical operations. Together, tuples handle fixed structured records and variable swapping, while sets handle uniqueness and comparing groups of items.

**Key Points:**
- **Single-Element Tuple & Immutability:** A tuple with one item must have a trailing comma, like `(5,)`, because `(5)` is just the integer `5` in parentheses.
- **Packing, Unpacking & Swapping:** Putting values into a tuple is packing (`t = 1, 2, 3`). Extracting them into variables is unpacking (`a, *b, c = [1, 2, 3, 4]` gives `b = [2, 3]`), and Python swaps two variables cleanly via `a, b = b, a`.
- **Sets & Uniqueness:** `set([1, 2, 2, 3])` automatically removes duplicates to produce `{1, 2, 3}` (note: an empty set must be created with `set()`, because `{}` creates an empty dictionary).
- **Adding & Removing (`add`, `discard` vs `remove`):** `s.add(x)` inserts an item. `s.remove(x)` raises a `KeyError` if `x` is missing, whereas `s.discard(x)` safely does nothing if `x` is not found.
- **Set Math Operations:** Use `|` (`union`) to combine all items, `&` (`intersection`) for common items, `-` (`difference`) for items in the first set only, and `^` (`symmetric_difference`) for items in either set but not both.

**Example:**
```python
# Single-element tuple vs integer
single = (5,)
not_a_tuple = (5)
print(type(single), type(not_a_tuple))  # Output: <class 'tuple'> <class 'int'>

# Packing, unpacking with *, and swapping
a, *middle, c = (10, 20, 30, 40, 50)
print(a, middle, c)                     # Output: 10 [20, 30, 40] 50

x, y = 1, 2
x, y = y, x
print("Swapped:", x, y)                 # Output: Swapped: 2 1

# Sets: removing duplicates, add, discard vs remove
nums = set([1, 2, 2, 3, 3])
nums.add(4)
nums.discard(99)                        # Safe: no error even though 99 is missing
nums.remove(2)                          # Removes 2 (raises KeyError if missing)
print("Set:", nums)                     # Output: Set: {1, 3, 4}

# Set operations
a_set = {1, 2, 3}
b_set = {3, 4, 5}
print("Union:", a_set | b_set)          # Output: Union: {1, 2, 3, 4, 5}
print("Intersection:", a_set & b_set)   # Output: Intersection: {3}
print("Difference:", a_set - b_set)     # Output: Difference: {1, 2}
print("Symmetric Diff:", a_set ^ b_set) # Output: Symmetric Diff: {1, 2, 4, 5}
```

**Hindi Summary:**
Tuple `()` ordered aur immutable (unchangeable) hota hai—single-item tuple ke liye `(5,)` comma zaroori hai, aur isse `a, *b, c = ...` unpacking aur `a, b = b, a` swapping bahut aasan ho jaati hai. Set `{}` unordered hota hai aur duplicates ko apne aap hata deta hai; `discard()` missing item par error nahi deta jabki `remove()` error deta hai. Sets par math operations jaise union `|`, intersection `&`, difference `-`, aur symmetric difference `^` directly use kiye ja sakte hain.
