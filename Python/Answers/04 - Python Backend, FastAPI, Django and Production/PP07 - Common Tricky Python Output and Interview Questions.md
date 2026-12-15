# PP07. Common Tricky Python Output and Interview Questions

**Interview Answer (Simple):**
Tricky Python output questions usually test your understanding of **mutable default arguments**, **late binding in closures**, **`is` vs `==` (object identity & integer interning)**, **shallow vs deep copies**, and **chained comparisons or tuple immutability**. Understanding *why* Python behaves this way—such as default arguments being evaluated once at function definition time (`def`), or closures looking up loop variables at call time—shows deep mastery of Python's execution model rather than just syntax memorization.

**Key Points:**
- **Mutable Default Argument:** `def f(x, lst=[]):` creates `lst` *once* when `def` runs, so every call shares the same list. Fix: use `lst=None` and `if lst is None: lst = []`.
- **Closure Late Binding:** `[lambda: i for i in range(3)]` all return `2` because `i` is looked up when the lambda is called, not when created. Fix: `lambda i=i: i`.
- **`is` vs `==`:** `==` checks value equality (`__eq__`), `is` checks memory identity (`id()`). CPython interns small ints (`-5` to `256`), so `256 is 256` is `True`, while `257 is 257` across statements can be `False`.
- **Tuple with Mutable Elements:** `t = ([1, 2], 3); t[0] += [4]` raises `TypeError` *after* mutating `t[0]` to `[1, 2, 4]`, because `+=` mutates the list in-place and then tries to reassign `t[0]`.
- **Chained Comparisons:** `1 < 2 < 3` is `(1 < 2) and (2 < 3)`, whereas `(1 < 2) < 3` evaluates `True < 3` -> `1 < 3` -> `True` (and `False == 0`!).

**Example:**
```python
# 1. Mutable default argument
def add_item(val, items=[]):
    items.append(val)
    return items

print("1.", add_item(1), add_item(2))  # Both print [1, 2] because same list!

# 2. Late binding closure
funcs = [lambda: i for i in range(3)]
print("2.", [f() for f in funcs])  # [2, 2, 2]
fixed = [lambda i=i: i for i in range(3)]
print("2b.", [f() for f in fixed])  # [0, 1, 2]

# 3. Tuple += gotcha
t = ([1, 2], 3)
try:
    t[0] += [4]
except TypeError as e:
    print("3.", type(e).__name__, "but t is:", t)  # TypeError, but t is ([1, 2, 4], 3)

# 4. Bool is a subclass of int
print("4.", True + True, {True: "yes", 1: "one", 1.0: "float"})
# {True: 'float'} because True == 1 == 1.0 and hash(True) == hash(1) == hash(1.0)

# 5. Chained comparison trap
print("5.", (10 > 5) == True, 10 > 5 == True)
# True, False! (10 > 5 == True means (10 > 5) and (5 == True) -> False)
```

**Hindi Summary:**
Python ke tricky output questions mostly 4 concepts check karte hain: **mutable default arguments** (`def f(a=[])` ek hi list share karta hai), **closure late binding** (loop ke lambdas last value capture karte hain), **`is` vs `==`** (`is` memory address check karta hai aur `-5` se `256` tak ints cached rehte hain), aur **tuple ke andar mutable list** par `+=` karne se `TypeError` aata hai par list phir bhi mutate ho jaati hai.
