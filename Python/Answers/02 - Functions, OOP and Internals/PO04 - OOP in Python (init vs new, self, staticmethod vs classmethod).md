# PO04. OOP in Python (__init__ vs __new__, self, @staticmethod vs @classmethod)

**Interview Answer (Simple):**
In Python OOP, object creation happens in two steps: `__new__(cls, ...)` actually allocates and returns the new instance, and `__init__(self, ...)` initializes its attributes after creation. `self` is the explicit reference to the current instance passed automatically as the first argument to instance methods. For methods that don't depend on a specific instance, `@classmethod` receives `cls` (the class itself) and is ideal for factory methods or modifying class state, whereas `@staticmethod` receives neither `self` nor `cls` and acts like a plain utility function namespaced inside the class.

**Key Points:**
- **`__new__` vs `__init__`:** `__new__` is a static-like creator that returns an instance (used for singletons or subclassing immutables like `str`, `tuple`, `int`); `__init__` must return `None` and only sets up `self`.
- **Why `self` is explicit:** Python passes the instance automatically when calling `obj.method()`, which translates to `Class.method(obj)`.
- **`@classmethod`:** Bound to `cls`, respects inheritance (calling `Child.from_str()` passes `Child` as `cls`), great for alternative constructors.
- **`@staticmethod`:** No implicit first argument (`self` or `cls`); groups helper logic logically with the class without needing instance/class state.

**Example:**
```python
class User:
    role = "member"

    def __new__(cls, name: str):
        # Allocate instance (custom creation logic goes here)
        instance = super().__new__(cls)
        return instance

    def __init__(self, name: str):
        self.name = name

    def describe(self) -> str:
        return f"{self.name} ({self.role})"

    @classmethod
    def from_email(cls, email: str):
        username = email.split("@")[0]
        return cls(username)

    @staticmethod
    def is_valid_email(email: str) -> bool:
        return "@" in email and "." in email.split("@")[-1]


print(User.is_valid_email("a@b.com"))  # True
u = User.from_email("neha@example.com")
print(u.describe())                    # neha (member)
```

**Hindi Summary:**
Python mein object banne ke do steps hote hain: `__new__` memory mein naya instance create karke return karta hai, aur `__init__` us instance (`self`) ke attributes initialize karta hai. `self` current object ka reference hota hai. `@classmethod` ko `cls` milta hai (alternative constructors/inheritance ke liye best), jabki `@staticmethod` ko na `self` milta hai na `cls`—ye class ke andar rakha ek normal utility function hota hai.
