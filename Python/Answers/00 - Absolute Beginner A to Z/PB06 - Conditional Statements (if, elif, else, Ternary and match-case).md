# PB06. Conditional Statements (if, elif, else, Ternary and match-case)

**Interview Answer (Simple):**
Conditional statements let your program make decisions and run different code blocks depending on whether a condition is `True` or `False`. You start with `if`, add optional `elif` ("else if") branches for extra checks, and finish with `else` as a fallback—and you can also nest `if` statements inside each other when needed. Python also evaluates non-boolean values as **truthy** or **falsy**: `0`, `""` (empty string), `[]` (empty list), and `None` are falsy, while non-empty values are truthy. For short one-line decisions, you can use a **ternary expression** (`x if condition else y`), and in Python 3.10+, **`match-case`** provides clean pattern matching against specific values.

**Key Points:**
- **`if` / `elif` / `else` & Nesting:** Python checks conditions from top to bottom and runs only the first matching block; nested `if` blocks handle multi-step checks.
- **Truthy and Falsy Values:** `0`, `0.0`, `""`, `[]`, `{}`, `None`, and `False` are falsy (treated as `False` in an `if`); almost everything else is truthy.
- **Ternary Expression:** `status = "Adult" if age >= 18 else "Minor"` assigns a value in a single readable line.
- **`match-case` (Python 3.10+):** Compares one variable against multiple `case` patterns, with `case _:` acting as the default fallback.

**Example:**
```python
# if / elif / else and nested if
score = 85
if score >= 90:
    grade = "A"
elif score >= 75:
    grade = "B"
    if score >= 85:
        print("Almost an A!")        # Output: Almost an A!
else:
    grade = "C"
print("Grade:", grade)               # Output: Grade: B

# Truthy / Falsy check
items = []
if not items:
    print("Cart is empty!")          # Output: Cart is empty!

# Ternary expression
age = 20
label = "Adult" if age >= 18 else "Minor"
print(label)                         # Output: Adult

# match-case (Python 3.10+)
role = "admin"
match role:
    case "admin":
        print("Full access")         # Output: Full access
    case "editor":
        print("Edit access")
    case _:
        print("Read-only access")
```

**Hindi Summary:**
Decision lene ke liye Python mein `if`, `elif`, `else` aur nested `if` use hote hain, aur `0`, `""`, `[]`, `None` jaise empty values ko **falsy** maana jaata hai. Ek line mein condition likhne ke liye ternary (`x if cond else y`) aur Python 3.10+ mein multiple fixed options check karne ke liye `match-case` use hota hai.
