# PO10. Metaclasses, Monkey Patching, Pickling and weakref

**Interview Answer (Simple):**
These are four advanced Python internals and runtime mechanisms:
- **Metaclasses** are the "classes of classes" (default is `type`); they control how a class itself is created, validated, or registered when the `class` block executes.
- **Monkey patching** is dynamically modifying or replacing a class, method, or module attribute at runtime without changing its source file (commonly used in tests or hotfixes).
- **Pickling (`pickle`)** serializes Python objects into a byte stream and deserializes them back (`dumps`/`loads`), though you must **never unpickle untrusted data** because it can execute arbitrary code.
- **`weakref`** creates a weak reference to an object that does **not** increment its reference count, allowing the garbage collector to free the object when no strong references remain (ideal for caches and avoiding reference cycles).

**Key Points:**
- **Metaclasses (`class MyMeta(type):`):** Override `__new__` or `__init__` to inspect/modify class attributes (`dct`) at class definition time; for simple cases, prefer `__init_subclass__` or class decorators.
- **Monkey Patching:** Useful for `unittest.mock.patch` or `pytest`'s `monkeypatch`, or libraries like `gevent.monkey.patch_all()`; risky in production application code because it creates hidden global state and hard-to-debug behavior.
- **Pickling (`pickle` / `json`):** `pickle` handles arbitrary Python types (classes, functions by reference) and is Python-specific, whereas `json` is safe and cross-language; unpickling executes `__reduce__` opcodes, making untrusted pickle payloads a Remote Code Execution (RCE) risk.
- **`weakref` (`weakref.ref`, `WeakValueDictionary`):** Prevents memory leaks in caches or observer registries by letting objects be garbage-collected automatically once callers drop strong references (note: built-in `int`, `str`, `list`, `dict` do not support weakrefs directly).

**Example:**
```python
import pickle
import weakref

# 1. Metaclass: enforce a class attribute at definition time
class RequireVersionMeta(type):
    def __new__(mcs, name, bases, namespace):
        if name != "BasePlugin" and "version" not in namespace:
            raise TypeError(f"{name} must define a 'version' attribute")
        return super().__new__(mcs, name, bases, namespace)

class BasePlugin(metaclass=RequireVersionMeta):
    pass

class AuthPlugin(BasePlugin):
    version = "1.0"

# 2. Monkey Patching
class Greeter:
    def greet(self):
        return "Hello"

Greeter.greet = lambda self: "Hi (patched)"
print(Greeter().greet())  # Hi (patched)

# 3. Pickling
data = {"user": "alice", "roles": ["admin"]}
blob = pickle.dumps(data)
print(pickle.loads(blob))  # {'user': 'alice', 'roles': ['admin']}

# 4. weakref: cache that doesn't prevent garbage collection
class Resource:
    def __init__(self, name):
        self.name = name

cache = weakref.WeakValueDictionary()
res = Resource("db_conn")
cache["db"] = res
print("db" in cache)  # True
del res               # Last strong reference gone -> GC frees it
print("db" in cache)  # False
```

**Hindi Summary:**
**Metaclass** class ko banane wali class hoti hai (default `type`), jo class creation ko customize karti hai. **Monkey patching** runtime par kisi class/module ke method ko dynamically replace karne ko kehte hain (zyadatar testing mein use hota hai). **Pickling** Python objects ko bytes mein serialize karta hai, par untrusted data ko unpickle nahi karna chahiye (RCE risk). **`weakref`** aisa reference banata hai jo object ka reference count nahi badhata, taaki caches memory leak na karein.