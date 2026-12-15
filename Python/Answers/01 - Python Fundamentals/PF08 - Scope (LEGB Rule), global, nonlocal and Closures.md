# PF08. Scope (LEGB Rule), global, nonlocal and Closures

**Interview Answer (Simple):**
Python resolves variable names using the **LEGB rule**: **L**ocal (inside the current function), **E**nclosing (outer functions for nested functions), **G**lobal (module level), and **B**uilt-in (`len`, `print`, etc.). By default, assigning to a variable inside a function creates a new local variable unless you explicitly declare `global` (to rebind a module-level variable) or `nonlocal` (to rebind an enclosing function's variable). A **closure** occurs when a nested function remembers and accesses variables from its enclosing scope even after the outer function has finished executing—which is the foundation for Python decorators.

**Key Points:**
- **LEGB Lookup Order:** Python searches `Local -> Enclosing -> Global -> Built-in`, raising `NameError` if not found anywhere.
- **`global` vs `nonlocal`:** `global` binds to the module scope; `nonlocal` binds to the nearest enclosing function scope (cannot skip to global).
- **UnboundLocalError:** Assigning to a variable anywhere in a function marks it local for the entire function; reading it before assignment raises `UnboundLocalError` unless `global`/`nonlocal` is used.
- **Closures:** Require (1) a nested function, (2) referencing an enclosing variable, and (3) returning the nested function. Captured variables are stored in `fn.__closure__`.

**Example:**
```python
x = "global"

def outer():
    x = "enclosing"
    count = 0

    def inner():
        nonlocal count
        count += 1
        return f"inner sees {x}, count={count}"

    return inner

fn = outer()  # outer() has finished, yet inner() remembers x and count
print(fn())   # inner sees enclosing, count=1
print(fn())   # inner sees enclosing, count=2

# Modify global variable explicitly
counter = 0
def inc_global():
    global counter
    counter += 1

inc_global()
print(counter)  # 1
```

**Hindi Summary:**
Python variable lookup **LEGB** order follow karta hai: Local -> Enclosing -> Global -> Built-in. Module variable modify karne ke liye `global` aur outer function ka variable modify karne ke liye `nonlocal` use hota hai; jab ek nested function outer function ke variables ko outer function khatam hone ke baad bhi yaad rakhta hai, use **closure** kehte hain.
