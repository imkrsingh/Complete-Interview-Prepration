# PF11. PEP 8, Namespaces, Underscore (_) Conventions and Python Implementations (CPython, PyPy)

**Interview Answer (Simple):**
**PEP 8** is Python's official style guide (4-space indentation, `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_CASE` for constants, 79/88-char line length). A **namespace** is a mapping from names to objects (Built-in, Global, Enclosing, Local) that prevents naming collisions. **CPython** is the default reference implementation written in C, **PyPy** uses a JIT compiler and is often the fastest for long-running pure-Python loops, **Jython** runs on the JVM, and **IronPython** targets .NET.

**Key Points:**
- **Strongly & Dynamically Typed:** Python is **dynamically typed** (types are checked at runtime) and **strongly typed** (no silent implicit coercion like `"5" + 2` -> `TypeError`).
- **Underscore `_` Conventions:** `_` holds the last expression in the REPL or marks an ignored loop variable (`for _ in range(3)`); `_var` means internal/protected; `__var` triggers name mangling; `__init__` is a reserved dunder method.
- **`.py` vs `.pyc` & `PYTHONPATH`:** `.py` is source code; `.pyc` is compiled bytecode cached in `__pycache__`. `PYTHONPATH` adds extra directories where Python searches for modules.
- **Tools for PEP 8 & Linting:** `ruff` (modern, ultra-fast), `flake8`, `pylint`, `black`, and `mypy`.

**Example:**
```python
# PEP 8 naming & underscore conventions
MAX_RETRIES = 3  # Constant: UPPER_CASE


class UserAccount:  # Class: PascalCase
    def __init__(self, name: str) -> None:
        self.name = name
        self._internal_flag = True  # Protected by convention
        self.__secret = "xyz"       # Name-mangled to _UserAccount__secret


# Ignoring unused values with _
for _ in range(2):
    print("Retry")

x, _, z = (1, 2, 3)
print(x, z)  # 1 3
```

**Hindi Summary:**
PEP 8 Python ka official coding style guide hai. Namespace variable names ko objects se map karta hai taaki name clash na ho. CPython default implementation hai, jabki PyPy JIT compiler ki wajah se pure Python loops mein sabse fast hota hai. `_` unused variable ya internal convention ke liye use hota hai.