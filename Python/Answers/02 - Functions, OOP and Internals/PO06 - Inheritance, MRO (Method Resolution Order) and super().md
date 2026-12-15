# PO06. Inheritance, MRO (Method Resolution Order) and super()

**Interview Answer (Simple):**
Python supports single, multilevel, and multiple inheritance, and resolves which class's method to call using the **Method Resolution Order (MRO)** computed by the **C3 Linearization** algorithm. C3 Linearization guarantees a consistent, deterministic order where children always appear before parents, left-to-right base class order is preserved, and each class is visited only once—even in diamond inheritance hierarchies. Calling `super()` does *not* necessarily call the direct parent class; instead, it delegates to the *next* class in the current object's MRO, enabling cooperative multiple inheritance.

**Key Points:**
- **Inspecting MRO:** Use `ClassName.__mro__` or `ClassName.mro()` to view the exact lookup chain ending in `object`.
- **Diamond problem solved:** In `class D(B, C)` where both `B` and `C` inherit from `A`, MRO is `[D, B, C, A, object]`, so `A.__init__` runs only once when all classes use `super()`.
- **`super()` is dynamic:** `super()` follows the MRO of `type(self)`, so `B`'s `super()` can resolve to `C` (a sibling) when instantiated via `D`.
- **Inconsistent MRO error:** If a hierarchy violates C3 constraints (e.g., `class C(A, B)` when `B` is a subclass of `A`), Python raises `TypeError: Cannot create a consistent method resolution order`.

**Example:**
```python
class Base:
    def greet(self):
        print("Base")


class Left(Base):
    def greet(self):
        print("Left")
        super().greet()


class Right(Base):
    def greet(self):
        print("Right")
        super().greet()


class Child(Left, Right):
    def greet(self):
        print("Child")
        super().greet()


c = Child()
c.greet()
# Output:
# Child
# Left
# Right
# Base

print([cls.__name__ for cls in Child.__mro__])
# ['Child', 'Left', 'Right', 'Base', 'object']
```

**Hindi Summary:**
Multiple inheritance mein kaunsa method pehle chalega, ye Python **MRO (Method Resolution Order)** aur **C3 Linearization** algorithm se decide karta hai—child hamesha parent se pehle aur left-to-right order mein aata hai. `super()` hamesha direct parent ko nahi, balki MRO list mein agle class ko call karta hai, jisse diamond inheritance mein base class sirf ek baar execute hoti hai. `ClassName.__mro__` se poora lookup order check kar sakte hain.
