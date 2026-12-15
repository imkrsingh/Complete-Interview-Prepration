# PB04. Operators in Python (Arithmetic, Comparison, Logical, Membership)

**Interview Answer (Simple):**
Operators are special symbols in Python that perform operations on values and variables. Arithmetic operators handle math (`+`, `-`, `*`, `/` for float division, `//` for floor/integer division, `%` for remainder, and `**` for power), while assignment shortcuts like `+=` and `-=` update a variable in place. Comparison operators (`==`, `!=`, `>`, `<`, `>=`, `<=`) compare values and return `True` or `False`, and logical operators (`and`, `or`, `not`) combine multiple conditions. Python also provides membership operators (`in`, `not in`) to check if an item exists in a sequence, and identity operators (`is`, `is not`) to check if two variables point to the exact same object in memory (commonly used with `None`).

**Key Points:**
- **Arithmetic & Assignment:** `/` always returns a `float` (`7 / 2` -> `3.5`), `//` drops the decimal (`7 // 2` -> `3`), `%` gives remainder (`7 % 2` -> `1`), `**` is exponent (`2 ** 3` -> `8`), and `x += 5` means `x = x + 5`.
- **Comparison & Logical:** Comparisons return a `bool`; `and` requires both conditions `True`, `or` requires at least one `True`, and `not` flips `True`/`False`.
- **Membership (`in` / `not in`) vs Identity (`is` / `is not`):** Use `in` to check if an element is inside a string/list; use `is None` (not `== None`) to check for `None`.
- **Operator Precedence:** Parentheses `()` run first, followed by `**`, then `* / // %`, then `+ -`, then comparisons, and finally `not`, `and`, `or`.

**Example:**
```python
# Arithmetic and assignment operators
print(7 / 2, 7 // 2, 7 % 2, 2 ** 3)  # Output: 3.5 3 1 8
score = 10
score += 5                           # score is now 15
print(score)                         # Output: 15

# Comparison and logical operators
age = 22
has_id = True
print(age >= 18 and has_id)          # Output: True
print(not (age < 18))                # Output: True

# Membership (in) and Identity (is)
fruits = ["apple", "banana"]
print("apple" in fruits)             # Output: True
print("mango" not in fruits)         # Output: True

data = None
print(data is None)                  # Output: True

# Precedence: () > ** > * > +
print(2 + 3 * 4, (2 + 3) * 4)        # Output: 14 20
```

**Hindi Summary:**
Python mein operators math (`+`, `-`, `*`, `/`, `//`, `%`, `**`), comparison (`==`, `>`, `<`), aur logic (`and`, `or`, `not`) ke liye use hote hain. Kisi list ya string mein item check karne ke liye `in` / `not in` aur `None` check karne ke liye `is` / `is not` use hota hai, aur calculation hamesha `()` -> `**` -> `* /` -> `+ -` ke order (precedence) mein chalti hai.
