# PC05. Type Hinting, mypy, Protocol and Structural Subtyping

**Interview Answer (Simple):**
Python type hints (PEP 484) annotate expected types for variables, parameters, and return values without enforcing them at runtime; static type checkers like `mypy` or `pyright` analyze these hints before execution to catch type bugs early. `typing.Protocol` (PEP 544) brings structural subtyping—also called static duck typing—where a class satisfies a type interface simply by implementing the required methods/attributes, without needing to inherit from a base class. Unlike `abc.ABC` (nominal subtyping, which requires explicit inheritance), `Protocol` works seamlessly with third-party classes you cannot modify.

**Key Points:**
- **Zero Runtime Overhead:** Type annotations are stored in `__annotations__` and ignored at runtime unless explicitly inspected (e.g., by Pydantic or FastAPI).
- **Static Checkers (`mypy` / `pyright`):** Perform type inference, check `Optional`/`Union` (`X | None` in 3.10+), generics, and catch `None` dereferences before code runs.
- **Nominal vs Structural Subtyping:** `ABC` requires `class Foo(MyABC):` (nominal); `Protocol` checks shape/methods only (structural).
- **`@runtime_checkable`:** Allows `isinstance(obj, MyProtocol)` checks at runtime (checks method/attribute presence, not full signatures).

**Example:**
```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Serializable(Protocol):
    def to_json(self) -> str: ...

# No inheritance from Serializable needed!
class User:
    def __init__(self, name: str) -> None:
        self.name = name

    def to_json(self) -> str:
        return f'{{"name": "{self.name}"}}'

def save(item: Serializable) -> None:
    print("Saving:", item.to_json())

user = User("Aarav")
save(user)  # Passes mypy & runs cleanly -> Saving: {"name": "Aarav"}
print("isinstance:", isinstance(user, Serializable))  # True
```

**Hindi Summary:**
Type hints runtime par enforce nahi hote, balki `mypy` ya `pyright` jaise static checkers run se pehle type bugs pakadte hain. `Protocol` structural subtyping (static duck typing) deta hai—agar kisi class mein required methods hain toh woh bina inheritance ke bhi `Protocol` ko satisfy kar leti hai, jabki `ABC` mein explicit inheritance zaroori hota hai.
