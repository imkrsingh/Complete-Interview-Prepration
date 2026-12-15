# PC07. Modern Python 3.11-3.13+ Features (ExceptionGroup, Faster CPython, tomllib, Self)

**Interview Answer (Simple):**
Modern Python (3.11–3.13+) brought major performance and ergonomics upgrades. **Python 3.11** introduced the Faster CPython **Specializing Adaptive Interpreter** (10–60% speedups), **`ExceptionGroup` & `except*`** for handling multiple concurrent errors (especially in `asyncio.TaskGroup`), **`tomllib`** in the standard library, and `typing.Self`. **Python 3.12** removed nesting/quote limits inside f-strings (PEP 701), and **Python 3.13** added experimental **free-threaded (no-GIL)** builds and an improved interactive REPL.

**Key Points:**
- **`ExceptionGroup` & `except*` (3.11):** Catch and handle multiple exceptions raised concurrently by `asyncio.TaskGroup` by exception type.
- **Faster CPython (3.11+):** Bytecode specialization + inline caching speeds up loops, function calls, and attribute lookups with zero code changes.
- **F-Strings Unleashed (3.12, PEP 701):** You can now reuse the same quotes, add comments, and write multi-line expressions inside `{...}` in f-strings.
- **Typing & Stdlib:** `typing.Self` for fluent/factory return types, `tomllib` for reading `pyproject.toml`, and `dataclass(slots=True, kw_only=True)`.

**Example:**
```python
from typing import Self

# 1. typing.Self (Python 3.11+)
class Builder:
    def set_name(self, name: str) -> Self:
        self.name = name
        return self

# 2. ExceptionGroup & except* (Python 3.11+)
try:
    raise ExceptionGroup("batch errors", [ValueError("bad id"), TypeError("bad type")])
except* ValueError as eg:
    print("Handled ValueErrors:", [str(e) for e in eg.exceptions])
except* TypeError as eg:
    print("Handled TypeErrors:", [str(e) for e in eg.exceptions])

# 3. PEP 701 f-string (Python 3.12+): same quotes allowed inside {}
user = {"name": "Zoya"}
print(f"Hello {user["name"]}")
```

**Hindi Summary:**
Python 3.11+ mein performance 10–60% fast hui hai, concurrent errors handle karne ke liye `ExceptionGroup` aur `except*` aaya, aur `typing.Self` + `tomllib` add hua. Python 3.12 mein f-strings ke quotes ki limit hat gayi, aur 3.13 mein experimental no-GIL build aaya.