# ⚡ Python — Complete Cheat Sheet (76 Q&As — Zero to Production)

> Every single question from **Python** (A-to-Z Beginner + Core/Production Interview) with its concise answer, Hindi recall, and direct link to the full file.

## 00 - Absolute Beginner A to Z

### 1. [PB01. Python Setup, Syntax, Indentation and Comments](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB01%20-%20Python%20Setup%2C%20Syntax%2C%20Indentation%20and%20Comments.md)
Python uses **indentation (4 spaces)** instead of `{}` to define code blocks, and no semicolons are needed at the end of lines. Run scripts with `python app.py` or test interactively in the Python REPL (`python`), and use `#` for single-line comments.

**Hindi Recall:** Python mein `{}` ki jagah 4-space indentation se block banta hai, `;` nahi lagta, aur `#` se comment likhte hain.

### 2. [PB02. Variables, Data Types and Type Casting](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB02%20-%20Variables%2C%20Data%20Types%20and%20Type%20Casting.md)
Python is dynamically typed—variables don't need type declarations (`x = 10`, `name = "Ali"`). Core types are `int`, `float`, `str`, `bool`, and `None`; check types with `type()` or `isinstance()`, and convert between them using `int()`, `float()`, `str()`, and `bool()`.

**Hindi Recall:** Python mein variable ka type khud detect hota hai (`int`, `float`, `str`, `bool`, `None`). Type badalne ko type casting (`int()`, `str()`) kehte hain.

### 3. [PB03. Input, Output and f-String Formatting](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB03%20-%20Input%2C%20Output%20and%20f-String%20Formatting.md)
`print()` displays output (supporting `sep=` and `end=`), while `input()` pauses for user input and **always returns a `str`** (so convert to `int`/`float` for math). Use **f-strings** (`f"Total: {price:.2f}"`) for clean, fast string interpolation.

**Hindi Recall:** `input()` hamesha string deta hai (math ke liye `int()` lagayein), aur `f"..."` formatting ke liye sabse clean tarika hai.

### 4. [PB04. Operators in Python (Arithmetic, Comparison, Logical, Membership)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB04%20-%20Operators%20in%20Python%20%28Arithmetic%2C%20Comparison%2C%20Logical%2C%20Membership%29.md)
Key operators: Arithmetic (`+`, `-`, `*`, `/` float division, `//` floor division, `%` modulo, `**` power), Comparison (`==`, `!=`, `<`, `>`), Logical (`and`, `or`, `not`), Membership (`in`, `not in`), and Identity (`is`, `is not`).

**Hindi Recall:** `/` decimal division deta hai, `//` integer floor division, `**` power, aur `in` membership check karne ke liye hota hai.

### 5. [PB05. Strings in Depth (Indexing, Slicing and String Methods)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB05%20-%20Strings%20in%20Depth%20%28Indexing%2C%20Slicing%20and%20String%20Methods%29.md)
Strings support 0-based and negative indexing (`s[-1]`) and slicing `s[start:stop:step]` (`s[::-1]` reverses a string). They are **immutable**, so methods like `.strip()`, `.lower()`, `.replace()`, `.split()`, and `",".join()` return a new string.

**Hindi Recall:** String immutable hoti hai; `s[::-1]` se reverse hoti hai aur `.split()` / `.join()` / `.strip()` sabse zyada use hone wale methods hain.

### 6. [PB06. Conditional Statements (if, elif, else, Ternary and match-case)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB06%20-%20Conditional%20Statements%20%28if%2C%20elif%2C%20else%2C%20Ternary%20and%20match-case%29.md)
Use `if` / `elif` / `else` for branching; empty values (`0`, `""`, `[]`, `{}`, `None`) evaluate to `False` (falsy). Python also supports inline ternary expressions (`a if cond else b`) and structural pattern matching (`match`/`case`, Python 3.10+).

**Hindi Recall:** `if / elif / else` decision-making ke liye hai; `0`, `""`, `[]`, `None` falsy hote hain. Python 3.10+ mein `match-case` bhi hai.

### 7. [PB07. Loops in Python (for, while, range, break, continue, enumerate, zip)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB07%20-%20Loops%20in%20Python%20%28for%2C%20while%2C%20range%2C%20break%2C%20continue%2C%20enumerate%2C%20zip%29.md)
`for` iterates over sequences/`range()`, while `while` runs as long as a condition is `True`. Use `break` to exit, `continue` to skip an iteration, `enumerate()` for `(index, value)`, and `zip()` to iterate multiple lists together.

**Hindi Recall:** `for` sequence par chalta hai aur `while` condition par. Index ke saath loop ke liye `enumerate()` aur do lists saath chalane ke liye `zip()` use karein.

### 8. [PB08. Lists in Depth (Indexing, Slicing, Methods and Nested Lists)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB08%20-%20Lists%20in%20Depth%20%28Indexing%2C%20Slicing%2C%20Methods%20and%20Nested%20Lists%29.md)
Lists are ordered, mutable collections (`[1, "a", True]`). Use `.append()` (1 item), `.extend()` (many items), `.insert()`, `.pop()` (by index), `.remove()` (by value), `.sort()` (in-place) vs `sorted()` (returns a new list).

**Hindi Recall:** `list` mutable aur ordered hoti hai—`append` ek item add karta hai, `extend` multiple items, aur `sorted()` original list ko bina badle nayi sorted list deta hai.

### 9. [PB09. Tuples and Sets in Depth (Unpacking and Set Operations)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB09%20-%20Tuples%20and%20Sets%20in%20Depth%20%28Unpacking%20and%20Set%20Operations%29.md)
**Tuples** are ordered and immutable (note single-element `(5,)` needs a comma) and support clean unpacking (`a, *b, c = nums`). **Sets** are unordered collections of unique elements supporting fast math operations: union (`|`), intersection (`&`), and difference (`-`).

**Hindi Recall:** Tuple immutable hota hai (unpacking aur `a, b = b, a` swap ke liye best), jabki Set duplicates hatata hai aur union/intersection fast karta hai.

### 10. [PB10. Dictionaries in Depth (Methods, Looping, defaultdict and Counter)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB10%20-%20Dictionaries%20in%20Depth%20%28Methods%2C%20Looping%2C%20defaultdict%20and%20Counter%29.md)
Dictionaries store `key: value` pairs. Always prefer `d.get(key, default)` over `d[key]` to avoid `KeyError`, loop with `d.items()`, and use `collections.defaultdict` or `collections.Counter` for grouping and frequency counting.

**Hindi Recall:** `dict` key-value store hai—safe access ke liye `.get()` use karein aur frequency counting ke liye `Counter` sabse easy hai.

### 11. [PB11. Functions from Scratch (def, return, lambda, map, filter, Recursion)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB11%20-%20Functions%20from%20Scratch%20%28def%2C%20return%2C%20lambda%2C%20map%2C%20filter%2C%20Recursion%29.md)
Define reusable blocks with `def` and send results back with `return` (unlike `print()`, which only displays). Python also supports one-line anonymous `lambda` functions, `map()`/`filter()`, and **recursion** (a function calling itself with a base case).

**Hindi Recall:** `def` se function banta hai aur `return` value wapas bhejta hai. `lambda` short inline function hai aur recursion mein base case zaroori hota hai.

### 12. [PB12. Modules, Packages and Python Standard Library](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB12%20-%20Modules%2C%20Packages%20and%20Python%20Standard%20Library.md)
Any `.py` file is a **module**, and a folder of modules is a **package**. Use `import` / `from ... import`, guard script entry points with `if __name__ == "__main__":`, and leverage built-in libraries like `math`, `random`, `datetime`, `pathlib`, `json`, and `re`.

**Hindi Recall:** Har `.py` file ek module hai; `if __name__ == "__main__":` se code sirf direct run par chalta hai, import karne par nahi.

### 13. [PB13. File Handling, pathlib, JSON and CSV in Python](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB13%20-%20File%20Handling%2C%20pathlib%2C%20JSON%20and%20CSV%20in%20Python.md)
Always open files with `with open(path, mode, encoding="utf-8") as f:` (`r`, `w`, `a`) so they auto-close. Use `pathlib.Path` for modern cross-platform paths, `json.load`/`dump` for JSON, and `csv.DictReader` for CSV files.

**Hindi Recall:** File hamesha `with open(...)` se kholein taaki auto-close ho; modern paths ke liye `pathlib.Path` aur JSON/CSV ke liye built-in `json`/`csv` modules use karein.

### 14. [PB14. OOP Basics from Zero (Class, Object, __init__, self and Inheritance)](../Python/Answers/00%20-%20Absolute%20Beginner%20A%20to%20Z/PB14%20-%20OOP%20Basics%20from%20Zero%20%28Class%2C%20Object%2C%20init%2C%20self%20and%20Inheritance%29.md)
A **class** is a blueprint and an **object** is an instance built from it. `__init__(self, ...)` initializes each object's attributes (`self` refers to the current instance), and **inheritance** (`class Dog(Animal):`) lets a child class reuse and override parent methods.

**Hindi Recall:** Class ek blueprint hai aur Object usse bana real instance. `__init__` attributes set karta hai, `self` current object ko refer karta hai, aur inheritance se parent ke features reuse hote hain.

## 01 - Python Fundamentals

### 1. [PF01. How Python Works (Interpreted, Bytecode, PVM and Memory Management)](../Python/Answers/01%20-%20Python%20Fundamentals/PF01%20-%20How%20Python%20Works%20%28Interpreted%2C%20Bytecode%2C%20PVM%20and%20Memory%20Management%29.md)
CPython compiles `.py` source code into platform-independent **bytecode** (`.pyc` cached in `__pycache__`), then executes that bytecode inside the **Python Virtual Machine (PVM)** stack-based loop. Everything in Python is an object stored on a private heap managed by Python's memory manager (`pymalloc` for small objects <= 512 bytes).

**Hindi Recall:** Python pehle `.py` ko bytecode (`.pyc`) mein compile karta hai, phir PVM us bytecode ko line-by-line execute karta hai. Memory private heap mein hoti hai aur small objects `pymalloc` manage karta hai.

### 2. [PF02. Mutable vs Immutable Data Types (List, Tuple, Set, Dict, String)](../Python/Answers/01%20-%20Python%20Fundamentals/PF02%20-%20Mutable%20vs%20Immutable%20Data%20Types%20%28List%2C%20Tuple%2C%20Set%2C%20Dict%2C%20String%29.md)
**Immutable** objects (`int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes`) cannot be changed in place—modifying them creates a new object with a new `id()`. **Mutable** objects (`list`, `dict`, `set`, `bytearray`) can be modified in place without changing their memory address, which is why only immutable (hashable) types can be dict keys or set elements.

**Hindi Recall:** Immutable (`int`, `str`, `tuple`) change karne par naya object banta hai; Mutable (`list`, `dict`, `set`) same memory location par modify hote hain.

### 3. [PF03. is vs == (Identity vs Equality) and Interning](../Python/Answers/01%20-%20Python%20Fundamentals/PF03%20-%20is%20vs%20%3D%3D%20%28Identity%20vs%20Equality%29%20and%20Interning.md)
`==` checks **value equality** (calls `__eq__`), whereas `is` checks **object identity** (`id(a) == id(b)`, same memory address). Always use `is None` / `is not None` for `None` checks; Python also interns small integers (`-5` to `256`) and identifier-like strings, which is an optimization, never rely on `is` for value comparison.

**Hindi Recall:** `==` value compare karta hai, `is` memory address (`id`). `None` ke liye hamesha `is None` use karein, numbers/strings ke liye `==`.

### 4. [PF04. Shallow Copy vs Deep Copy (copy vs deepcopy)](../Python/Answers/01%20-%20Python%20Fundamentals/PF04%20-%20Shallow%20Copy%20vs%20Deep%20Copy%20%28copy%20vs%20deepcopy%29.md)
`copy.copy(obj)` (or `list.copy()`, `[:]`) creates a new outer container, but nested mutable objects still share references with the original. `copy.deepcopy(obj)` recursively clones the outer container and all nested objects so mutations in the copy never affect the original.

**Hindi Recall:** Shallow copy sirf outer list/dict naya banata hai (nested objects shared rehte hain). Deep copy andar ke saare nested objects ko bhi naya clone karta hai.

### 5. [PF05. List vs Tuple vs Set vs Dict (Internals and Time Complexity)](../Python/Answers/01%20-%20Python%20Fundamentals/PF05%20-%20List%20vs%20Tuple%20vs%20Set%20vs%20Dict%20%28Internals%20and%20Time%20Complexity%29.md)
- **`list`:** Dynamic array of pointers — $O(1)$ index access & amortized `append`, $O(n)$ search & insert at index 0.
- **`tuple`:** Fixed-size immutable array — smaller memory footprint, faster creation, hashable if elements are hashable.
- **`set` / `dict`:** Hash tables — average $O(1)$ lookup, insert, and delete; `dict` preserves insertion order since Python 3.7.

**Hindi Recall:** `list` dynamic array hai ($O(1)$ index, $O(n)$ search), `tuple` immutable & compact hai, aur `set`/`dict` hash table hain ($O(1)$ lookup).

### 6. [PF06. Comprehensions (List, Dict, Set) vs Generator Expressions](../Python/Answers/01%20-%20Python%20Fundamentals/PF06%20-%20Comprehensions%20%28List%2C%20Dict%2C%20Set%29%20vs%20Generator%20Expressions.md)
Comprehensions (`[x for x in ...]`, `{k: v ...}`, `{x ...}`) build the entire collection eagerly in memory, making them fast for small/medium data. Generator expressions (`(x for x in ...)`) yield items lazily one by one in $O(1)$ memory—ideal for large streams, `sum()`, `any()`, or `all()`.

**Hindi Recall:** List/Dict comprehension poora data ek saath memory mein banata hai, jabki generator expression `(x for x in ...)` lazy hota hai aur $O(1)$ memory leta hai.

### 7. [PF07. *args, **kwargs and Default Mutable Argument Trap](../Python/Answers/01%20-%20Python%20Fundamentals/PF07%20-%20args%2C%20kwargs%20and%20Default%20Mutable%20Argument%20Trap.md)
`*args` collects extra positional arguments as a `tuple`, and `**kwargs` collects extra keyword arguments as a `dict`. Default parameter values in Python are evaluated **once at function definition time** (`def f(a=[])`), so mutating a default list/dict persists across calls—always default to `None` and initialize inside the function.

**Hindi Recall:** `*args` tuple aur `**kwargs` dict leta hai. Default argument function define hote waqt sirf ek baar evaluate hota hai, isliye `def f(x=[])` bug deta hai—`x=None` use karein.

### 8. [PF08. Scope (LEGB Rule), global, nonlocal and Closures](../Python/Answers/01%20-%20Python%20Fundamentals/PF08%20-%20Scope%20%28LEGB%20Rule%29%2C%20global%2C%20nonlocal%20and%20Closures.md)
Python resolves names in **LEGB** order: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in. `global` rebinds a module-level variable; `nonlocal` rebinds a variable in the nearest enclosing function scope, which is essential for stateful **closures** (and watch out for late-binding closures in loops).

**Hindi Recall:** Python variable lookup **LEGB** order mein karta hai. Outer function ke variable ko modify karne ke liye `nonlocal` aur module variable ke liye `global` use hota hai.

## 02 - Functions, OOP and Internals

### 9. [PO01. Decorators in Python (With Arguments and functools.wraps)](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO01%20-%20Decorators%20in%20Python%20%28With%20Arguments%20and%20functools.wraps%29.md)
A decorator is a higher-order function that wraps another function to add behavior (logging, auth, caching, retries) without modifying its source. Always use `@functools.wraps(func)` on the wrapper to preserve `__name__`, `__doc__`, and signatures; parameterized decorators add an outer factory function.

**Hindi Recall:** Decorator ek wrapper function hai jo bina original code badle extra functionality add karta hai. `@functools.wraps` lagana zaroori hai taaki function ka metadata preserve rahe.

### 10. [PO02. Generators, Iterators and yield vs return](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO02%20-%20Generators%2C%20Iterators%20and%20yield%20vs%20return.md)
An **iterator** implements `__iter__()` and `__next__()` and raises `StopIteration` when exhausted. A **generator** is a simpler way to build an iterator using `yield`, which pauses function execution, preserves local state, and resumes on the next `next()` call—enabling lazy pipelines and `yield from` delegation.

**Hindi Recall:** `return` function ko khatam kar deta hai, jabki `yield` state save karke pause karta hai aur agle `next()` par wahin se resume hota hai.

### 11. [PO03. Context Managers (with Statement, __enter__/__exit__ and contextlib)](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO03%20-%20Context%20Managers%20%28with%20Statement%2C%20enter-exit%20and%20contextlib%29.md)
Context managers guarantee resource setup and cleanup (files, DB connections, locks) even if an exception occurs, via `__enter__()` and `__exit__(exc_type, exc_val, exc_tb)` (or `async with` via `__aenter__`/`__aexit__`). You can write them cleanly using `@contextlib.contextmanager` with `try/finally` around `yield`.

**Hindi Recall:** `with` statement resources (file, DB connection) ko error aane par bhi safely close karta hai. Class mein `__enter__`/`__exit__` ya `@contextmanager` use karte hain.

### 12. [PO04. OOP in Python (__init__ vs __new__, self, @staticmethod vs @classmethod)](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO04%20-%20OOP%20in%20Python%20%28init%20vs%20new%2C%20self%2C%20staticmethod%20vs%20classmethod%29.md)
`__new__(cls)` **creates** and returns the new instance (used for singletons or subclassing immutable types), while `__init__(self)` **initializes** it. `@classmethod` receives `cls` (great for alternative constructors), whereas `@staticmethod` receives neither `self` nor `cls` (utility helper).

**Hindi Recall:** `__new__` object create karta hai aur `__init__` usmein values initialize karta hai. `@classmethod` ko `cls` milta hai (factory methods ke liye), `@staticmethod` ko kuch nahi.

### 13. [PO05. Dunder (Magic) Methods, __str__ vs __repr__, __eq__ and __hash__](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO05%20-%20Dunder%20%28Magic%29%20Methods%2C%20str%20vs%20repr%2C%20eq%20and%20hash.md)
Dunder methods let custom classes integrate with Python syntax (`len()`, `+`, `==`, `in`). `__repr__` is unambiguous for developers/debugging, while `__str__` is user-friendly (`print()`). If you override `__eq__`, Python sets `__hash__ = None` (making instances unhashable) unless you also implement a consistent `__hash__`.

**Hindi Recall:** `__repr__` developers ke liye unambiguous string deta hai, `__str__` end-user ke liye. `__eq__` override karne par `__hash__` bhi define karna padta hai agar object ko set/dict mein rakhna ho.

### 14. [PO06. Inheritance, MRO (Method Resolution Order) and super()](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO06%20-%20Inheritance%2C%20MRO%20%28Method%20Resolution%20Order%29%20and%20super%28%29.md)
Python supports multiple inheritance and resolves the diamond problem using **C3 Linearization** (inspectable via `ClassName.mro()`). `super()` delegates to the **next class in the MRO**, not necessarily the direct parent, ensuring each ancestor in cooperative multiple inheritance runs once.

**Hindi Recall:** Multiple inheritance mein diamond problem solve karne ke liye Python **C3 Linearization (MRO)** use karta hai. `super()` MRO mein next class ko call karta hai.

### 15. [PO07. Encapsulation, Property Decorators and Dataclasses vs Pydantic](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO07%20-%20Encapsulation%2C%20Property%20Decorators%20and%20Dataclasses%20vs%20Pydantic.md)
Python uses naming conventions (`_protected`, `__private` name-mangling) and `@property` for getter/setter validation without breaking attribute syntax. `@dataclass` removes boilerplate (`__init__`, `__repr__`, `__eq__`) for internal data, while **Pydantic** adds **runtime type validation, coercion, and JSON serialization** for API boundaries.

**Hindi Recall:** `@property` se getter/setter clean rehte hain. `@dataclass` boilerplate kam karta hai, jabki **Pydantic** runtime par data validate aur parse karta hai.

### 16. [PO08. Garbage Collection (Reference Counting, Cyclic GC) and __slots__](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO08%20-%20Garbage%20Collection%20%28Reference%20Counting%2C%20Cyclic%20GC%29%20and%20slots.md)
CPython's primary memory reclamation is immediate **reference counting** (`sys.getrefcount`), backed by a **generational cyclic GC** (generations 0, 1, 2) to clean reference cycles. Defining `__slots__` on a class replaces the per-instance `__dict__` with a fixed tuple-like layout, cutting memory usage significantly for millions of objects.

**Hindi Recall:** Python turant **reference counting** se memory free karta hai, aur circular references ke liye **cyclic GC** chalata hai. `__slots__` `__dict__` hata kar memory bachata hai.

## 03 - Concurrency, Asyncio and Typing

### 17. [PC01. Global Interpreter Lock (GIL) and Python 3.13+ Free-Threading](../Python/Answers/03%20-%20Concurrency%2C%20Asyncio%20and%20Typing/PC01%20-%20Global%20Interpreter%20Lock%20%28GIL%29%20and%20Python%203.13%2B%20Free-Threading.md)
The **GIL** is a mutex in CPython that allows only one thread to execute Python bytecode at a time per process, protecting reference counts. It does **not** block I/O-bound threads (the GIL is released during I/O and C extensions like NumPy), and Python 3.13+ introduces experimental **free-threaded builds (`python3.13t`)** without the GIL (PEP 703).

**Hindi Recall:** GIL ki wajah se ek process mein ek waqt par ek hi thread Python bytecode chalata hai—CPU-bound tasks slow hote hain, par I/O-bound threads fast rehte hain. Python 3.13+ mein no-GIL experimental support aa gaya hai.

### 18. [PC02. Multithreading vs Multiprocessing vs Asyncio (When to Use Which)](../Python/Answers/03%20-%20Concurrency%2C%20Asyncio%20and%20Typing/PC02%20-%20Multithreading%20vs%20Multiprocessing%20vs%20Asyncio%20%28When%20to%20Use%20Which%29.md)
- **Multiprocessing:** Best for **CPU-bound** work (bypassing the GIL using separate processes/cores).
- **Multithreading:** Best for **blocking I/O** with sync libraries (`requests`, legacy DB drivers).
- **Asyncio:** Best for **high-concurrency non-blocking I/O** (thousands of network/DB calls on a single thread).

**Hindi Recall:** CPU-heavy kaam ke liye **Multiprocessing**, blocking I/O ke liye **Multithreading**, aur high-concurrency async I/O (FastAPI, websockets) ke liye **Asyncio** use karein.

### 19. [PC03. Asyncio Event Loop, Coroutines, Tasks and gather vs TaskGroup](../Python/Answers/03%20-%20Concurrency%2C%20Asyncio%20and%20Typing/PC03%20-%20Asyncio%20Event%20Loop%2C%20Coroutines%2C%20Tasks%20and%20gather%20vs%20TaskGroup.md)
`async def` defines a **coroutine**; calling it returns a coroutine object that runs when `await`ed or scheduled as an `asyncio.Task` on the event loop. `asyncio.gather()` runs tasks concurrently and returns results, while Python 3.11+ `asyncio.TaskGroup` provides **structured concurrency** (cancelling sibling tasks automatically if one fails).

**Hindi Recall:** `async def` coroutine banata hai; `asyncio.create_task()` use concurrently schedule karta hai. `TaskGroup` (3.11+) safe hai kyunki ek task fail hone par baaki cancel ho jaate hain.

### 20. [PC04. Exception Handling (try-except-else-finally and Custom Exceptions)](../Python/Answers/03%20-%20Concurrency%2C%20Asyncio%20and%20Typing/PC04%20-%20Exception%20Handling%20%28try-except-else-finally%20and%20Custom%20Exceptions%29.md)
`try` runs risky code, `except` catches specific exceptions, `else` runs **only if no exception occurred**, and `finally` **always runs** for cleanup. Raise domain-specific custom exceptions inheriting from `Exception`, and preserve tracebacks with `raise NewError(...) from err`.

**Hindi Recall:** `else` tab chalta hai jab koi error na aaye, aur `finally` hamesha chalta hai. Context preserve karne ke liye `raise ... from err` use karein.

### 21. [PC05. Type Hinting, mypy, Protocol and Structural Subtyping](../Python/Answers/03%20-%20Concurrency%2C%20Asyncio%20and%20Typing/PC05%20-%20Type%20Hinting%2C%20mypy%2C%20Protocol%20and%20Structural%20Subtyping.md)
Python type hints are **not enforced at runtime** by CPython—static type checkers like **`mypy`** or **`pyright`** verify them before runtime. `typing.Protocol` enables **structural subtyping (static duck typing)**: any class implementing the required methods matches the protocol without explicit inheritance.

**Hindi Recall:** Type hints runtime par enforce nahi hote; `mypy`/`pyright` unhe static check karte hain. `Protocol` se bina inheritance ke duck typing type-safe ho jaati hai.

### 22. [PC06. Virtual Environments, pip, Poetry, uv and pyproject.toml](../Python/Answers/03%20-%20Concurrency%2C%20Asyncio%20and%20Typing/PC06%20-%20Virtual%20Environments%2C%20pip%2C%20Poetry%2C%20uv%20and%20pyproject.toml.md)
Virtual environments (`venv`) isolate project dependencies from the global Python interpreter. `pyproject.toml` (PEP 518/621) is the modern unified config standard, and **`uv`** (Rust-based) or **Poetry** manage lockfiles, resolution, and virtualenvs much faster and more reproducibly than raw `pip` + `requirements.txt`.

**Hindi Recall:** `venv` project dependencies ko isolate karta hai. `pyproject.toml` modern standard hai, aur `uv` / `Poetry` fast reproducible lockfiles dete hain.

## 04 - Python Backend, FastAPI, Django and Production

### 23. [PP01. FastAPI vs Flask vs Django (When to Choose Which)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP01%20-%20FastAPI%20vs%20Flask%20vs%20Django%20%28When%20to%20Choose%20Which%29.md)
- **FastAPI:** Async-first, Pydantic validation, automatic OpenAPI docs — best for modern high-performance APIs and AI/ML microservices.
- **Django:** Batteries-included (ORM, Admin, Auth, Migrations) — best for full-featured monolithic web apps and rapid MVPs.
- **Flask:** Minimal, flexible WSGI microframework — best for small services or custom stacks.

**Hindi Recall:** High-performance async APIs ke liye **FastAPI**, full-stack batteries-included app ke liye **Django**, aur lightweight custom service ke liye **Flask** chunein.

### 24. [PP02. FastAPI Internals (ASGI vs WSGI, Dependency Injection and Pydantic)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP02%20-%20FastAPI%20Internals%20%28ASGI%20vs%20WSGI%2C%20Dependency%20Injection%20and%20Pydantic%29.md)
FastAPI runs on **ASGI** (via Starlette + Uvicorn), supporting async I/O, WebSockets, and HTTP/2, unlike synchronous **WSGI** (Gunicorn/Flask). It uses **Pydantic** for fast Rust-backed validation/serialization and `Depends()` for composable, testable dependency injection (DB sessions, auth). Note: never call blocking sync code inside `async def` routes—use `def` routes (run in a threadpool) or async drivers.

**Hindi Recall:** FastAPI ASGI par chalta hai (async + WebSockets), Pydantic se validate karta hai, aur `Depends()` se clean DI deta hai. `async def` route mein blocking sync call mat karein.

### 25. [PP03. SQLAlchemy and Django ORM (N+1 Query Problem and Optimization)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP03%20-%20SQLAlchemy%20and%20Django%20ORM%20%28N%2B1%20Query%20Problem%20and%20Optimization%29.md)
The **N+1 query problem** happens when fetching N parent rows triggers N extra queries for their lazy-loaded children. Fix it with eager loading: in **Django**, use `select_related()` (SQL `JOIN` for FK/OneToOne) and `prefetch_related()` (separate `IN` query for M2M/reverse FK); in **SQLAlchemy**, use `joinedload()` or `selectinload()`.

**Hindi Recall:** N+1 problem mein 1 parent query ke baad N child queries chalti hain. Django mein `select_related`/`prefetch_related` aur SQLAlchemy mein `joinedload`/`selectinload` se fix karein.

### 26. [PP04. Celery, Background Tasks and Distributed Queues in Python](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP04%20-%20Celery%2C%20Background%20Tasks%20and%20Distributed%20Queues%20in%20Python.md)
Use **FastAPI `BackgroundTasks`** only for lightweight fire-and-forget work inside the same process (e.g., sending a quick email). For heavy, retryable, or scheduled jobs (PDFs, payments, ML inference), use **Celery** (or Dramatiq/ARQ) with Redis/RabbitMQ as a broker—always designing tasks to be **idempotent** with `acks_late=True` and exponential backoff retries.

**Hindi Recall:** Chhote in-process kaam ke liye `BackgroundTasks`, par reliable retries, scheduling aur heavy jobs ke liye **Celery + Redis/RabbitMQ** use karein (tasks idempotent rakhein).

### 27. [PP05. Testing in Python (pytest, Fixtures, Mocking and Parametrize)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP05%20-%20Testing%20in%20Python%20%28pytest%2C%20Fixtures%2C%20Mocking%20and%20Parametrize%29.md)
`pytest` uses plain `assert` statements, reusable **fixtures** (with `function`/`module`/`session` scopes and `yield` teardown), `@pytest.mark.parametrize` for data-driven tests, and `monkeypatch` or `unittest.mock.patch` (always patch **where the object is looked up**, not where it is defined).

**Hindi Recall:** `pytest` mein fixtures setup/teardown handle karte hain, `@pytest.mark.parametrize` multiple test cases chalata hai, aur mocking hamesha import hone wale module path par karein.

### 28. [PP06. Logging, Profiling and Debugging Memory Leaks in Python](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP06%20-%20Logging%2C%20Profiling%20and%20Debugging%20Memory%20Leaks%20in%20Python.md)
In production, replace `print()` with structured JSON logging (`logging` / `structlog` with correlation IDs). Profile CPU bottlenecks with **`cProfile`** or **`py-spy`** (low-overhead sampling in prod), and catch memory leaks (unbounded caches, global lists, circular refs) using **`tracemalloc`**, `gc.get_objects()`, or `objgraph`.

**Hindi Recall:** Production mein `print` ki jagah structured `logging` use karein, CPU ke liye `cProfile`/`py-spy`, aur memory leaks pakadne ke liye `tracemalloc` use karein.

### 29. [PP07. Common Tricky Python Output and Interview Questions](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP07%20-%20Common%20Tricky%20Python%20Output%20and%20Interview Questions.md)
Classic traps interviewers love: late-binding closures in loops (`lambda: i`), `a += b` mutating a list inside a tuple (`t = ([1],)`), `bool` being a subclass of `int` (`True + True == 2`, `{True: 'a', 1: 'b'}` having length 1), and chained comparisons (`1 < 2 < 3` vs `(1 < 2) < 3`).

**Hindi Recall:** Loop closures (`lambda i=i`), tuple ke andar list mutation, `True == 1` dict key collision, aur chained comparisons classic Python interview traps hain.

### 30. [PP08. Python Coding Problems (Two Sum, LRU Cache, Rate Limiter, Flatten)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP08%20-%20Python%20Coding%20Problems%20%28Two%20Sum%2C%20LRU%20Cache%2C%20Rate%20Limiter%2C%20Flatten%29.md)
Must-know Pythonic coding patterns: **Two Sum** ($O(n)$ with `dict`), **LRU Cache** (`collections.OrderedDict` or `functools.lru_cache`), **Sliding Window Rate Limiter** (`collections.deque` of timestamps), and **Recursive/Generator Flatten** (`yield from`).

**Hindi Recall:** Two Sum (`dict`), LRU Cache (`OrderedDict`), Rate Limiter (`deque`), aur Nested List Flatten (`yield from`) sabse zyada pooche jaane wale Python coding problems hain.

## 05 - Additional Core, DB, Security & Data Essentials

### 31. [PF09. Pass by Object Reference (Call by Value vs Reference) and Python 2 vs 3](../Python/Answers/01%20-%20Python%20Fundamentals/PF09%20-%20Pass%20by%20Object%20Reference%20%28Call%20by%20Value%20vs%20Reference%29%20and%20Python%202%20vs%203.md)
Python uses **Pass-by-Object-Reference**: mutating a mutable argument inside a function affects the caller, while reassigning a parameter never does. Python 3 made `print()` a function, strings Unicode by default, and `/` float division.

**Hindi Recall:** Python pass-by-object-reference use karta hai—mutable object mutate karne par bahar bhi badalta hai, par reassign karne par nahi.

### 32. [PF10. Regular Expressions (re Module - match, search, findall, sub)](../Python/Answers/01%20-%20Python%20Fundamentals/PF10%20-%20Regular%20Expressions%20%28re%20Module%20-%20match%2C%20search%2C%20findall%2C%20sub%29.md)
`re.match()` checks only the start of a string, `re.search()` finds the first match anywhere, `re.findall()` returns all matches, and `re.sub()` replaces patterns—always use raw strings `r"..."`.

**Hindi Recall:** `match` start check karta hai, `search` kahin bhi pehla match, `findall` saare matches, aur `sub` replace karta hai.

### 33. [PO09. Abstract Base Classes (ABC), Polymorphism and Composition vs Inheritance](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO09%20-%20Abstract%20Base%20Classes%20%28ABC%29%2C%20Polymorphism%20and%20Composition%20vs%20Inheritance.md)
`abc.ABC` + `@abstractmethod` enforces a contract that subclasses must implement. Prefer **Composition ("has-a")** over deep **Inheritance ("is-a")** for flexible, decoupled design.

**Hindi Recall:** `ABC` se abstract class banti hai jo child classes ko method implement karne par majboor karti hai; deep inheritance se behtar composition hota hai.

### 34. [PO10. Metaclasses, Monkey Patching, Pickling and weakref](../Python/Answers/02%20-%20Functions%2C%20OOP%20and%20Internals/PO10%20-%20Metaclasses%2C%20Monkey%20Patching%2C%20Pickling%20and%20weakref.md)
A **metaclass** (`type`) is the class of a class. **Monkey patching** modifies classes/modules at runtime (useful in tests, risky in prod). **`pickle`** serializes Python objects (never unpickle untrusted data!), and **`weakref`** references objects without preventing GC.

**Hindi Recall:** Metaclass class ko banati hai, monkey patching runtime par behavior badalta hai, aur `pickle` untrusted data par kabhi use nahi karna chahiye.

### 35. [PP09. Python Database Connectivity (DB-API, Cursors, Transactions and SQL Injection)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP09%20-%20Python%20Database%20Connectivity%20%28DB-API%2C%20Cursors%2C%20Transactions%20and%20SQL%20Injection%29.md)
Always use **parameterized queries** (`cursor.execute("SELECT * FROM users WHERE id = %s", (uid,))`) instead of f-strings to prevent SQL injection, and manage transactions with `with conn:` (`commit`/`rollback`).

**Hindi Recall:** SQL queries mein kabhi f-string na lagayein—hamesha parameterized queries use karein taaki SQL injection na ho.

### 36. [PP10. HTTP APIs (requests, httpx) and Web Scraping (BeautifulSoup)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP10%20-%20HTTP%20APIs%20%28requests%2C%20httpx%29%20and%20Web%20Scraping%20%28BeautifulSoup%29.md)
Use `requests` (sync) or `httpx` (sync + async) with explicit **timeouts** and `raise_for_status()`. For HTML parsing, use `BeautifulSoup`; for JS-rendered pages, use `Playwright` or `Selenium`.

**Hindi Recall:** API calls mein `requests`/`httpx` ke saath timeout zaroor dein, aur HTML scraping ke liye `BeautifulSoup` use karein.

### 37. [PP11. Python Security Best Practices (hashlib, bcrypt, secrets and Injection)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP11%20-%20Python%20Security%20Best%20Practices%20%28hashlib%2C%20bcrypt%2C%20secrets%20and%20Injection%29.md)
Hash passwords with `bcrypt`/`argon2` (not plain SHA-256), generate tokens with `secrets` (not `random`), avoid `eval()`, `pickle` on untrusted data, and `shell=True` in `subprocess`.

**Hindi Recall:** Passwords ke liye `bcrypt`/`argon2`, tokens ke liye `secrets`, aur `eval`/`shell=True` se hamesha bachein.

### 38. [PP12. NumPy and Pandas Essentials (Arrays vs Lists and DataFrames)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP12%20-%20NumPy%20and%20Pandas%20Essentials%20%28Arrays%20vs%20Lists%20and%20DataFrames%29.md)
**NumPy `ndarray`** stores homogeneous contiguous C-typed data enabling fast vectorized operations without Python loop overhead; **Pandas `DataFrame`** builds tabular filtering, `groupby`, and CSV/SQL I/O on top of NumPy.

**Hindi Recall:** NumPy contiguous memory aur C-level vectorization ki wajah se Python lists se bahut fast hota hai; Pandas tabular data ke liye best hai.

### 39. [PP13. Python Built-in Utilities (functools, itertools, dir, help, ord, chr)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP13%20-%20Python%20Built-in%20Utilities%20%28functools%2C%20itertools%2C%20dir%2C%20help%2C%20ord%2C%20chr%29.md)
Key standard utilities: `functools` (`lru_cache`, `partial`, `reduce`), `itertools` (`chain`, `groupby`, `islice`, `permutations`), `dir()`/`help()` for introspection, and `ord()`/`chr()` for ASCII/Unicode conversion.

**Hindi Recall:** `functools` (`lru_cache`, `partial`) aur `itertools` (`chain`, `islice`) interview coding ko bahut clean banate hain.

### 40. [PP14. More Python Coding Problems (Palindrome, Anagram, Fibonacci, File Word Count)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP14%20-%20More%20Python%20Coding%20Problems%20%28Palindrome%2C%20Anagram%2C%20Fibonacci%2C%20File%20Word%20Count%29.md)
Classic interview coding drills: Palindrome (two-pointer / slicing), Anagram (`Counter`), Fibonacci generator (`yield`), and top-K word frequency in a file (`Counter.most_common`).

**Hindi Recall:** Palindrome, Anagram (`Counter`), Fibonacci (`yield`), aur File Word Count Python ke classic coding questions hain.

### 41. [PF11. PEP 8, Namespaces, Underscore (_) Conventions and Python Implementations](../Python/Answers/01%20-%20Python%20Fundamentals/PF11%20-%20PEP%208%2C%20Namespaces%2C%20Underscore%20%28_%29%20Conventions%20and%20Python%20Implementations%20%28CPython%2C%20PyPy%29.md)
PEP 8 is Python's style guide; namespaces map names to objects (LEGB); CPython is the default C implementation while **PyPy** (JIT) is fastest for pure-Python loops.

**Hindi Recall:** PEP 8 style guide hai, namespace names ko objects se map karta hai, aur PyPy JIT ke karan pure Python loops mein sabse fast hai.

### 42. [PF12. Stack, Queue (deque), Heap (heapq) and array Module](../Python/Answers/01%20-%20Python%20Fundamentals/PF12%20-%20Stack%2C%20Queue%20%28deque%29%2C%20Heap%20%28heapq%29%20and%20array%20Module%20in%20Python.md)
Use `list` for LIFO Stack ($O(1)$), `collections.deque` for FIFO Queue ($O(1)$ `popleft`), `heapq` for min-heap Priority Queues ($O(\log n)$), and `array.array` for compact typed arrays.

**Hindi Recall:** Stack ke liye `list`, Queue ke liye `deque`, aur Priority Queue ke liye `heapq` use karein.

### 43. [PC07. Modern Python 3.11-3.13+ Features (ExceptionGroup, Faster CPython, tomllib, Self)](../Python/Answers/03%20-%20Concurrency%2C%20Asyncio%20and%20Typing/PC07%20-%20Modern%20Python%203.11-3.13%2B%20Features%20%28ExceptionGroup%2C%20Faster%20CPython%2C%20tomllib%2C%20Self%29.md)
Python 3.11+ brings 10–60% speedups (specializing adaptive interpreter), `ExceptionGroup`/`except*`, `tomllib`, `typing.Self`; 3.12 removes f-string quote limits (PEP 701); 3.13 adds experimental no-GIL.

**Hindi Recall:** Python 3.11+ mein `ExceptionGroup`/`except*`, `tomllib`, `typing.Self`, 3.12 mein flexible f-strings, aur 3.13 mein experimental no-GIL aaya hai.

### 44. [PP15. Classic Python Coding Drills (Prime, Star Pattern, Capitals in File, Common Elements)](../Python/Answers/04%20-%20Python%20Backend%2C%20FastAPI%2C%20Django%20and%20Production/PP15%20-%20Classic%20Python%20Coding%20Drills%20%28Prime%20Number%2C%20Star%20Pattern%2C%20Capital%20Letters%20in%20File%2C%20Common%20Elements%29.md)
Prime check in $O(\sqrt{n})$, star triangle (`"*" * i`), common elements via `set(a) & set(b)`, and streaming `sum(1 for line in f for ch in line if ch.isupper())` for file capital count.

**Hindi Recall:** Prime (`sqrt(n)`), common elements (`set(a) & set(b)`), aur file capitals (`ch.isupper()`) classic entry-level coding drills hain.

## 06 - Data Science, AI, Kafka, DSA & Deployment

### 45. [PP16. Matplotlib, Seaborn and Data Visualization Essentials](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP16%20-%20Matplotlib%2C%20Seaborn%20and%20Data%20Visualization%20Essentials%20in%20Python.md)
`Matplotlib` is the low-level plotting foundation (`fig, ax = plt.subplots()`), while `Seaborn` builds statistical plots (`heatmap`, `pairplot`, `boxplot`) on top of Pandas DataFrames.

**Hindi Recall:** `Matplotlib` base plotting library hai aur `Seaborn` Pandas ke upar statistical charts (heatmap, boxplot) easily banata hai.

### 46. [PP17. Scikit-Learn and Machine Learning Pipeline](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP17%20-%20Scikit-Learn%20and%20Machine%20Learning%20Pipeline%20in%20Python.md)
Always wrap preprocessing (`StandardScaler`, `OneHotEncoder`) and the model inside `sklearn.pipeline.Pipeline` and fit **only on `X_train`** to prevent **data leakage**.

**Hindi Recall:** Data leakage rokne ke liye preprocessing aur model ko `Pipeline` mein daalkar sirf `X_train` par `fit()` karein.

### 47. [PP18. PyTorch, TensorFlow and Deep Learning Basics](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP18%20-%20PyTorch%2C%20TensorFlow%20and%20Deep%20Learning%20Basics%20in%20Python.md)
**PyTorch** uses Pythonic dynamic computation graphs (`nn.Module`, `loss.backward()`, `optimizer.step()`), making it dominant in research and GenAI; **TensorFlow/Keras** offers high-level `.fit()` and production serving.

**Hindi Recall:** PyTorch dynamic graphs aur Pythonic training loop ke liye popular hai; TensorFlow/Keras `.fit()` ke saath production serving mein use hota hai.

### 48. [PP19. Python AI Engineering (OpenAI, Gemini, LangChain Python and FastAPI Streaming)](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP19%20-%20Python%20AI%20Engineering%20%28OpenAI%2C%20Gemini%2C%20LangChain%20Python%20and%20FastAPI%20Streaming%29.md)
Call LLMs via `google-genai` or `openai` Python SDKs with Pydantic structured outputs, orchestrate RAG/Agents with LangChain/LangGraph, and stream tokens in FastAPI using `StreamingResponse` (`text/event-stream`).

**Hindi Recall:** Python AI apps mein `google-genai`/`openai` SDK + Pydantic structured output aur FastAPI `StreamingResponse` se token streaming hoti hai.

### 49. [PP20. Apache Kafka with Python (confluent-kafka, aiokafka, Consumer Groups and DLQ)](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP20%20-%20Apache%20Kafka%20with%20Python%20%28confluent-kafka%2C%20aiokafka%2C%20Consumer%20Groups%20and%20DLQ%29.md)
Use `confluent-kafka` (C-based, fastest) or `aiokafka` (async). Scale consumers horizontally with **Consumer Groups** (1 partition per consumer in a group), commit offsets after processing, and route poison pills to a **DLQ**.

**Hindi Recall:** Python mein `confluent-kafka`/`aiokafka` use hota hai; Consumer Groups se scaling hoti hai aur failed messages DLQ mein jaate hain.

### 50. [PP21. DSA in Python (Binary Search, Sliding Window, BFS-DFS, Trees and DP)](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP21%20-%20DSA%20in%20Python%20%28Binary%20Search%2C%20Sliding%20Window%2C%20BFS-DFS%2C%20Trees%20and%20DP%29.md)
Pythonic DSA toolkit: `bisect` for Binary Search, `deque` for BFS & Sliding Window, `heapq` for Top-K/Dijkstra, and `@functools.lru_cache` for instant top-down DP memoization.

**Hindi Recall:** Python DSA mein `bisect`, `deque` (BFS), `heapq`, aur `@lru_cache` (DP memoization) sabse bade shortcuts hain.

### 51. [PP22. Python Packaging, Dockerizing FastAPI-Django and Production Deployment](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP22%20-%20Python%20Packaging%2C%20Dockerizing%20FastAPI-Django%20and%20Production%20Deployment%20%28Gunicorn%2C%20Uvicorn%29.md)
Use multi-stage Docker builds (`python:3.12-slim` + `uv`), run as a non-root user, and serve with **Gunicorn + UvicornWorker** (or `uvicorn --workers`) behind Nginx/ALB.

**Hindi Recall:** Production mein `python:3.12-slim` + `uv` multi-stage Docker build, non-root user, aur Gunicorn + Uvicorn workers use karein.

## 07 - FastAPI Complete A-to-Z

### 52. [FA01. FastAPI Basics, Routing, Path-Query Params and Request-Response Models](../Python/Answers/06%20-%20FastAPI%20Complete%20A%20to%20Z/FA01%20-%20FastAPI%20Basics%2C%20Routing%2C%20Path-Query%20Params%20and%20Request-Response%20Models.md)
Organize endpoints with `APIRouter`, validate Path/Query/Body using Pydantic v2 (`Field`), auto-generate `/docs`, and set `response_model` to strip sensitive fields.

**Hindi Recall:** `APIRouter` se routes modular bante hain, Pydantic se auto-validation + `/docs` milta hai, aur `response_model` sensitive fields hide karta hai.

### 53. [FA02. FastAPI Dependency Injection, Lifespan, Middleware, CORS and Error Handling](../Python/Answers/06%20-%20FastAPI%20Complete%20A%20to%20Z/FA02%20-%20FastAPI%20Dependency%20Injection%2C%20Lifespan%2C%20Middleware%2C%20CORS%20and%20Error%20Handling.md)
Use `Depends()` + `yield` for DB session cleanup, `lifespan` for startup/shutdown pools, `CORSMiddleware`/HTTP middleware for cross-cutting concerns, and `@app.exception_handler` for uniform JSON errors.

**Hindi Recall:** `Depends()` + `yield` cleanup deta hai, `lifespan` startup/shutdown pools handle karta hai, aur middleware CORS/timing ke liye hota hai.

### 54. [FA03. FastAPI Authentication (OAuth2, JWT, RBAC) and Async SQLAlchemy](../Python/Answers/06%20-%20FastAPI%20Complete%20A%20to%20Z/FA03%20-%20FastAPI%20Authentication%20%28OAuth2%2C%20JWT%2C%20RBAC%29%20and%20Async%20SQLAlchemy%20Integration.md)
Extract Bearer tokens with `OAuth2PasswordBearer`, verify JWTs in `get_current_user`, enforce RBAC via `require_role()`, and query DBs non-blockingly with SQLAlchemy 2.0 `AsyncSession`.

**Hindi Recall:** `OAuth2PasswordBearer` + `get_current_user` se JWT auth aur `require_role()` se RBAC banta hai; DB ke liye `AsyncSession` use karein.

### 55. [FA04. FastAPI WebSockets, SSE Streaming, Testing (TestClient) and Project Structure](../Python/Answers/06%20-%20FastAPI%20Complete%20A%20to%20Z/FA04%20-%20FastAPI%20WebSockets%2C%20SSE%20Streaming%2C%20Testing%20%28TestClient%29%20and%20Project%20Structure.md)
Build real-time APIs with `@app.websocket` and `StreamingResponse`, test cleanly with `TestClient` + `app.dependency_overrides`, and separate `routers/`, `schemas/`, `models/`, and `services/`.

**Hindi Recall:** `@app.websocket` se real-time chat, `TestClient` + `dependency_overrides` se mocking, aur `routers/` + `services/` se clean structure banta hai.

### 56. [PP23. Classical ML Algorithms, Bias-Variance, Regularization and Evaluation Metrics](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP23%20-%20Classical%20ML%20Algorithms%2C%20Bias-Variance%2C%20Regularization%20and%20Evaluation%20Metrics.md)
Balance **Bias** (underfitting) vs **Variance** (overfitting) using **L1/L2** regularization; use Random Forest/XGBoost for tabular data and Precision/Recall/F1/ROC-AUC for imbalanced classes.

**Hindi Recall:** Underfitting = high bias, overfitting = high variance. L1/L2 overfitting rokta hai, aur imbalanced data mein Precision/Recall/F1 dekhte hain.

### 57. [PP24. Transformers, Self-Attention, HuggingFace and Fine-Tuning (LoRA, QLoRA, PEFT)](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP24%20-%20Transformers%2C%20Self-Attention%2C%20HuggingFace%20and%20Fine-Tuning%20%28LoRA%2C%20QLoRA%2C%20PEFT%29.md)
Transformers use parallel **Self-Attention**; fine-tune 7B+ LLMs cheaply using **LoRA** (small rank adapters) and **QLoRA** (4-bit base + LoRA) via HuggingFace `peft`.

**Hindi Recall:** Transformers Self-Attention par chalte hain; poora LLM train karne ki jagah **LoRA / QLoRA** se sirf chhote adapters fine-tune karte hain.

### 58. [PP25. LLM Serving, Quantization (GGUF, AWQ), vLLM, Ollama and KV-Cache](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP25%20-%20LLM%20Serving%2C%20Quantization%20%28GGUF%2C%20AWQ%29%2C%20vLLM%2C%20Ollama%20and%20KV-Cache.md)
**KV-Cache** avoids recomputing past tokens, **4-bit Quantization (`AWQ`/`GGUF`)** cuts VRAM ~4x, and **vLLM (PagedAttention)** / **Ollama** serve OpenAI-compatible endpoints fast.

**Hindi Recall:** KV-Cache aur 4-bit quantization VRAM/latency bachate hain; production mein **vLLM** aur local mein **Ollama** best hain.

### 59. [PP26. MLOps in Python (MLflow, Model Registry, Drift Detection and Feature Stores)](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP26%20-%20MLOps%20in%20Python%20%28MLflow%2C%20Model%20Registry%2C%20Drift%20Detection%20and%20Feature%20Stores%29.md)
Track runs & promote models with **MLflow**, prevent training-serving skew via **Feature Stores**, and monitor **Data Drift** vs **Concept Drift** in production.

**Hindi Recall:** MLflow experiments/models track karta hai, Feature Store skew rokta hai, aur production mein Data/Concept Drift monitor karte hain.

### 60. [PP27. Beginner to Advanced Python Project Ideas (CLI, FastAPI, Django, Scraping)](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP27%20-%20Beginner%20to%20Advanced%20Python%20Project%20Ideas%20%28CLI%2C%20FastAPI%2C%20Django%2C%20Scraping%2C%20Automation%29.md)
Build 2–3 real projects: CLI Expense Tracker (Beginner) → FastAPI + PostgreSQL + Redis + Celery + `pytest` (Intermediate) → URL Shortener / Kafka Pipeline + Docker (Advanced).

**Hindi Recall:** CLI tool se start karke FastAPI + DB + Redis + Celery + Docker project banayein aur GitHub par deploy karein.

### 61. [PP28. Python AI, ML and RAG Project Ideas with Interview Defense Guide](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP28%20-%20Python%20AI%2C%20ML%20and%20RAG%20Project%20Ideas%20with%20Interview%20Defense%20Guide.md)
High-impact AI/ML projects: Production RAG API (FastAPI SSE + Qdrant + Citations), LangGraph Agent, and ML Prediction Service (Scikit-Learn + MLflow)—defend with Problem → Stack → Challenges → Eval.

**Hindi Recall:** RAG API, LangGraph Agent, ya MLflow Prediction API banakar **Problem → Stack → Challenges → Eval** format mein defend karein.

### 62. [PP29. Industry-Level Data Engineering, Scraping, Automation & FinTech Projects](../Python/Answers/05%20-%20Python%20Data%20Science%2C%20AI%20and%20Advanced%20Production/PP29%20-%20Industry-Level%20Data%20Engineering%2C%20Scraping%2C%20Automation%20and%20FinTech%20Python%20Projects.md)
Build an Async Distributed Scraper (`Semaphore` + backoff), Kafka ETL Pipeline (dedup + DLQ), RFM Recommender (Pandas + K-Means + Redis), or Async Health Monitor (`TaskGroup`).

**Hindi Recall:** Async Scraper (`Semaphore`), Kafka ETL (DLQ), RFM Recommender, aur Async Health Monitor strong Data/Automation projects hain.
