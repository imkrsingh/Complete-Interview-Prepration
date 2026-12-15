# PB11. Functions from Scratch (def, return, lambda, map, filter, Recursion)

**Interview Answer (Simple):**
A function is a reusable block of code defined with the `def` keyword that performs a specific task whenever you call it, helping you avoid repeating the same logic. Functions can accept inputs (parameters), process them, and send back a result using `return`. Python also supports short one-line anonymous functions using `lambda`, functional helpers like `map()` and `filter()`, and recursion—where a function calls itself to solve smaller subproblems until it hits a stopping condition.

**Key Points:**
- **Parameters, Arguments & Defaults:** Parameters are the variable names in `def func(a, b=10):`, while arguments are the actual values passed when calling it—either by position `func(5, 20)` or by keyword `func(b=20, a=5)`.
- **`return` vs `print` & Docstrings:** `print()` only displays text on the screen and returns `None`, whereas `return` sends a usable value back to the caller; a triple-quoted docstring `"""..."""` on the first line documents what the function does.
- **`lambda` Functions:** Small, unnamed single-expression functions written as `lambda x: x * 2`, often used inline where a short callback is needed.
- **`map()` and `filter()`:** `map(fn, iterable)` applies a function to every item, and `filter(fn, iterable)` keeps only the items where the function returns `True` (wrap either in `list()` to view results).
- **Recursion & Base Case:** A recursive function calls itself on a smaller input and must have a **base case** (stopping condition) so it does not loop forever and crash with `RecursionError`.

**Example:**
```python
# def, parameters, default args, docstring, and return
def greet(name, greeting="Hello"):
    """Return a greeting message for the given name."""
    return f"{greeting}, {name}!"

print(greet("Riya"))                        # Output: Hello, Riya!
print(greet(greeting="Hi", name="Kabir"))   # Output: Hi, Kabir!

# lambda, map(), and filter()
nums = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x ** 2, nums))
evens = list(filter(lambda x: x % 2 == 0, nums))
print("Squared:", squared)                  # Output: Squared: [1, 4, 9, 16, 25]
print("Evens:", evens)                      # Output: Evens: [2, 4]

# Basic recursion with a base case
def factorial(n):
    if n <= 1:          # Base case: stops recursion
        return 1
    return n * factorial(n - 1)

print("5! =", factorial(5))                 # Output: 5! = 120
```

**Hindi Summary:**
Function ek reusable code block hai jo `def` se banta hai; isme parameters (default ya keyword arguments ke saath) pass kiye jaate hain aur `return` se result wapas milta hai (jabki `print` sirf screen par dikhata hai). Chhote one-line functions ke liye `lambda`, aur lists transform/select karne ke liye `map()` aur `filter()` use hote hain. Recursion mein function khud ko call karta hai aur infinite loop se bachne ke liye ek base case zaroori hota hai.
