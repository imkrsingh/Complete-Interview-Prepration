# PF07. *args, **kwargs and Default Mutable Argument Trap

**Interview Answer (Simple):**
`*args` collects extra positional arguments into a `tuple`, while `**kwargs` collects extra keyword arguments into a `dict`, allowing functions to accept a variable number of arguments. The **default mutable argument trap** happens when you use a mutable object like `[]` or `{}` as a default parameter value: Python evaluates default arguments **once at function definition time**, not on each call. As a result, all calls that omit that argument share and mutate the exact same object. The standard fix is to default to `None` and create a new mutable object inside the function body.

**Key Points:**
- **`*args` and `**kwargs`:** `*` unpacks/packs positional arguments as a `tuple`; `**` unpacks/packs keyword arguments as a `dict`. Parameter order must be: `(pos, *args, kw_only, **kwargs)`.
- **Why the Trap Happens:** Default values are stored in `func.__defaults__` when `def` executes, so a default list `items=[]` persists across calls.
- **Standard Fix:** Use `items=None` and `if items is None: items = []` inside the function.

**Example:**
```python
# 1. *args and **kwargs
def log_event(level, *args, **kwargs):
    print(f"[{level}] args={args}, kwargs={kwargs}")

log_event("INFO", "user_login", "ok", user_id=42, ip="127.0.0.1")

# 2. Default Mutable Argument Trap (BUG)
def add_item_buggy(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add_item_buggy("a"))  # ['a']
print(add_item_buggy("b"))  # ['a', 'b'] -> unexpected!

# 3. Correct Fix using None
def add_item_safe(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket

print(add_item_safe("a"))   # ['a']
print(add_item_safe("b"))   # ['b']
```

**Hindi Summary:**
`*args` extra positional arguments ko `tuple` mein aur `**kwargs` extra keyword arguments ko `dict` mein collect karta hai. Default mutable argument trap tab hota hai jab hum `def f(x=[])` likhte hain—kyunki default value function define hote waqt sirf ek baar banti hai aur har call mein share hoti hai; isse bachne ke liye hamesha `x=None` use karein.
