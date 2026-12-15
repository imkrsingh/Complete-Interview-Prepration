# PO07. Encapsulation, Property Decorators and Dataclasses vs Pydantic

**Interview Answer (Simple):**
Python enforces encapsulation by convention rather than strict access modifiers: a single leading underscore (`_attr`) signals "internal/protected," while a double leading underscore (`__attr`) triggers name mangling (`_ClassName__attr`) to avoid accidental subclass collisions. The `@property` decorator lets you expose a method as a read/write attribute so you can add validation or lazy computation without changing the caller's interface. For data-holding classes, `@dataclass` reduces boilerplate (`__init__`, `__repr__`, `__eq__`) using standard library type hints without runtime enforcement, whereas **Pydantic** (`BaseModel`) performs runtime type coercion, strict validation, and JSON serialization.

**Key Points:**
- **Naming conventions:** `_x` is a polite convention for internal use; `__x` mangles to `_Class__x` (not true security, just collision avoidance).
- **`@property`:** Combines `@property` (getter), `@x.setter` (validation on assignment), and `@x.deleter` while keeping `obj.x` syntax.
- **`@dataclass` (stdlib):** Zero external dependencies, fast, supports `frozen=True`, `slots=True`, `field(default_factory=...)`, but does *not* validate types at runtime.
- **Pydantic `BaseModel`:** Third-party library (core to FastAPI) that validates and coerces input data at runtime, raises `ValidationError`, and provides `.model_dump()` / `.model_validate_json()`.

**Example:**
```python
from dataclasses import dataclass, field


class BankAccount:
    def __init__(self, balance: float):
        self._balance = balance  # internal convention

    @property
    def balance(self) -> float:
        return self._balance

    @balance.setter
    def balance(self, value: float) -> None:
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value


@dataclass(frozen=True)
class Config:
    host: str
    port: int = 8000
    tags: list[str] = field(default_factory=list)


acc = BankAccount(100)
acc.balance = 250
print(acc.balance)  # 250

cfg = Config(host="localhost")
print(cfg)          # Config(host='localhost', port=8000, tags=[])
```

**Hindi Summary:**
Python mein encapsulation convention se hota hai: `_var` internal ke liye aur `__var` name mangling (`_Class__var`) ke liye. `@property` getter/setter logic ko normal attribute access (`obj.x`) jaisa clean rakhta hai. `@dataclass` boilerplate (`__init__`, `__repr__`, `__eq__`) hatata hai bina runtime type checking ke, jabki **Pydantic** runtime par data validate, coerce aur JSON serialize karta hai.
