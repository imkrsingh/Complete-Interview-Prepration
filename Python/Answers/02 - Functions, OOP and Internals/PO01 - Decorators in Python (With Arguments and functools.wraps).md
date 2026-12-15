# PO01. Decorators in Python (With Arguments and functools.wraps)

**Interview Answer (Simple):**
A decorator in Python is a higher-order function that takes another function (or class), adds extra behavior to it without modifying its source code, and returns a new wrapped function. Under the hood, `@my_decorator` is syntactic sugar for `func = my_decorator(func)`. When a decorator itself needs arguments (like `@repeat(n=3)`), you use a three-level nested structure: a decorator factory that accepts the arguments and returns the actual decorator. Always use `@functools.wraps(func)` on the inner wrapper so the original function's `__name__`, `__doc__`, and metadata are preserved.

**Key Points:**
- **First-class functions & closures:** Decorators work because Python functions can be passed as arguments, returned from other functions, and capture enclosing variables via closures.
- **Decorator with arguments:** Requires a 3-layer function: `factory(args) -> decorator(func) -> wrapper(*args, **kwargs)`.
- **Why `functools.wraps` matters:** Without `@wraps(func)`, the decorated function's `__name__` becomes `'wrapper'` and its docstring is lost, breaking debugging, logging, and frameworks like FastAPI/Flask.
- **Stacking decorators:** Multiple decorators apply bottom-up (closest to `def` wraps first), while execution happens top-down.

**Example:**
```python
from functools import wraps


def repeat(times: int):
    """Decorator factory that repeats a function call `times` times."""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator


@repeat(times=3)
def greet(name: str) -> str:
    """Return a greeting message."""
    print(f"Hello, {name}!")
    return f"Greeted {name}"


output = greet("Aarav")
# Prints "Hello, Aarav!" three times
print(output)          # Greeted Aarav
print(greet.__name__)  # greet (preserved by @wraps)
print(greet.__doc__)   # Return a greeting message.
```

**Hindi Summary:**
Decorator ek function hota hai jo kisi doosre function ke behavior ko bina uska original code change kiye extend karta hai (`@dec` matlab `func = dec(func)`). Agar decorator ko khud arguments chahiye (jaise `@repeat(3)`), toh 3-level nested function (decorator factory) banate hain. Inner `wrapper` par `@functools.wraps(func)` zaroor lagate hain taaki original function ka `__name__` aur `__doc__` metadata safe rahe.
