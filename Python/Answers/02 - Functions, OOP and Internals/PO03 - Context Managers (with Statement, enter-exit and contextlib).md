# PO03. Context Managers (with Statement, __enter__/__exit__ and contextlib)

**Interview Answer (Simple):**
A context manager in Python manages resource setup and deterministic cleanup using the `with` statement—for example, closing files, releasing locks, or rolling back database transactions even if an exception occurs. Class-based context managers implement two dunder methods: `__enter__()`, which runs at the start of the `with` block and returns the bound resource, and `__exit__(exc_type, exc_val, exc_tb)`, which always runs on exit to clean up. Alternatively, `@contextlib.contextmanager` lets you write a context manager as a generator function where code before `yield` is setup and code in `finally` after `yield` is cleanup.

**Key Points:**
- **Guaranteed cleanup:** `__exit__` executes whether the `with` block finishes normally or raises an exception, replacing verbose `try...finally` boilerplate.
- **Exception handling in `__exit__`:** Returning `True` from `__exit__` suppresses the raised exception; returning `False` or `None` lets it propagate.
- **`contextlib.contextmanager`:** Turns a single-`yield` generator into a context manager; wrap the `yield` in `try...finally` so cleanup still runs if the caller raises an error.
- **Async & multiple contexts:** `async with` uses `__aenter__` / `__aexit__`, and `contextlib.ExitStack` manages a dynamic number of context managers.

**Example:**
```python
from contextlib import contextmanager


class ManagedResource:
    def __init__(self, name: str):
        self.name = name

    def __enter__(self):
        print(f"Acquiring {self.name}")
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"Releasing {self.name}")
        if exc_type is ValueError:
            print(f"Handled error: {exc_val}")
            return True  # Suppress ValueError
        return False


@contextmanager
def open_session(label: str):
    print(f"Start session: {label}")
    try:
        yield label.upper()
    finally:
        print(f"Close session: {label}")


with ManagedResource("DB") as res:
    raise ValueError("bad query")
# Output: Acquiring DB -> Releasing DB -> Handled error: bad query

with open_session("auth") as s:
    print(f"Using {s}")
# Output: Start session: auth -> Using AUTH -> Close session: auth
```

**Hindi Summary:**
Context manager `with` statement ke saath resources (files, DB connections, locks) ko safely open aur automatically close karne ke liye use hota hai, chahe beech mein exception hi kyun na aa jaye. Class mein `__enter__` setup karta hai aur `__exit__` cleanup karta hai (agar `__exit__` `True` return kare toh exception suppress ho jata hai). Short syntax ke liye `@contextlib.contextmanager` aur `try...finally` ke saath `yield` use karte hain.
