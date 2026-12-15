# PB02. Variables, Data Types and Type Casting

**Interview Answer (Simple):**
A variable in Python is like a labeled box that stores data in memory, created simply by assigning a value with `=` (no need to declare its type beforehand). Variable names must start with a letter or underscore `_`, cannot start with a number, cannot use reserved keywords like `if` or `for`, and are case-sensitive (`age` and `Age` are different). Python has core built-in data types: `int` (whole numbers), `float` (decimals), `str` (text), `bool` (`True`/`False`), and `None` (represents nothing/empty). You can inspect a value's type using `type()` or `isinstance()`, and convert between types explicitly using `int()`, `float()`, `str()`, and `bool()`.

**Key Points:**
- **Variables & Naming Rules:** Use `snake_case` (e.g., `user_age = 25`); names can contain letters, digits, and `_`, but cannot start with a digit or contain spaces/hyphens.
- **Core Data Types:** `int` (`10`), `float` (`3.14`), `str` (`"hello"`), `bool` (`True`/`False`), and `None` (`NoneType` for missing/empty values).
- **Checking Types:** `type(x)` returns the exact class of `x`, while `isinstance(x, int)` safely returns `True` or `False` (preferred in real code).
- **Explicit Type Casting:** Functions like `int("42")`, `float("3.5")`, `str(100)`, and `bool(0)` convert values from one type to another (invalid conversions like `int("abc")` raise a `ValueError`).

**Example:**
```python
# Creating variables of different data types
age = 21                # int
price = 99.50           # float
name = "Priya"          # str
is_active = True        # bool
middle_name = None      # NoneType

# Checking types
print(type(age))                  # Output: <class 'int'>
print(isinstance(price, float))   # Output: True

# Explicit type casting
num_text = "50"
total = int(num_text) + 10
print(total)                      # Output: 60

print(float(5))                   # Output: 5.0
print(str(2025) + " Year")        # Output: 2025 Year
print(bool(0), bool("hi"))        # Output: False True
```

**Hindi Summary:**
Variable ek naam wala container hai jisme hum data store karte hain bina type bataye, jaise `age = 21`. Python ke main data types `int`, `float`, `str`, `bool`, aur `None` hain—inka type `type()` ya `isinstance()` se check kar sakte hain aur `int()`, `float()`, `str()`, `bool()` se ek type se dusre type mein convert (cast) kar sakte hain.
