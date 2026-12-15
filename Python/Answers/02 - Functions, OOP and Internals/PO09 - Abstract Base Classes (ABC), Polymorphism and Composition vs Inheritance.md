# PO09. Abstract Base Classes (ABC), Polymorphism and Composition vs Inheritance

**Interview Answer (Simple):**
**Abstract Base Classes (`abc.ABC`)** define a formal interface/contract that subclasses must implement using `@abstractmethod`—you cannot instantiate an abstract class directly until all abstract methods are overridden. **Polymorphism** means different classes can be used interchangeably through a shared interface (either via inheritance/ABC or Python's **duck typing**—"if it walks like a duck and quacks like a duck"). **Composition vs Inheritance** is a core design choice: inheritance models an **"is-a"** relationship (`Dog` is an `Animal`), while composition models a **"has-a"** relationship (`Car` has an `Engine`), and composition is generally preferred because it avoids tight coupling and brittle deep hierarchies.

**Key Points:**
- **ABC (`abc.ABC`, `@abstractmethod`):** Enforces at instantiation time (`TypeError`) that subclasses implement required methods; also supports `@property` abstract properties and `Protocol` (`typing.Protocol`) for structural/static duck typing.
- **Polymorphism in Python:** Works both via **subtyping** (shared base class/ABC) and **duck typing** (any object with the expected method signature works, no shared parent required).
- **Inheritance ("is-a"):** Good for genuine specialization and shared base behavior, but deep hierarchies become rigid and fragile (fragile base class problem) and complicate MRO with multiple inheritance.
- **Composition ("has-a"):** Embeds collaborator objects as attributes and delegates work to them; makes behavior swappable at runtime (Dependency Injection) and far easier to unit test with mocks.
- **Rule of Thumb:** Favor **composition over inheritance** unless there is a true hierarchical "is-a" relationship with shared invariants.

**Example:**
```python
from abc import ABC, abstractmethod

# 1. Abstract Base Class (enforces contract)
class PaymentGateway(ABC):
    @abstractmethod
    def pay(self, amount: float) -> str:
        pass

class StripeGateway(PaymentGateway):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via Stripe"

class RazorpayGateway(PaymentGateway):
    def pay(self, amount: float) -> str:
        return f"Paid ${amount:.2f} via Razorpay"

# PaymentGateway()  # Raises TypeError: Can't instantiate abstract class

# 2. Composition ("has-a") + Polymorphism
class CheckoutService:
    def __init__(self, gateway: PaymentGateway):
        self.gateway = gateway          # Composed dependency

    def process_order(self, total: float) -> str:
        return self.gateway.pay(total)  # Polymorphic call

# Swap implementations without changing CheckoutService
print(CheckoutService(StripeGateway()).process_order(99.0))
print(CheckoutService(RazorpayGateway()).process_order(99.0))
```

**Hindi Summary:**
**ABC (`abc.ABC`)** ek contract define karta hai jisme `@abstractmethod` subclasses ko implement karna zaroori hota hai, warna object instantiate nahi hoga. **Polymorphism** ka matlab hai alag-alag classes ko ek common interface (ya duck typing) se same tarike se use karna. **Inheritance** "is-a" relationship ke liye hota hai aur **Composition** "has-a" relationship ke liye—real projects mein **composition** ko prefer kiya jaata hai kyunki code loosely coupled aur test karna aasaan rehta hai.