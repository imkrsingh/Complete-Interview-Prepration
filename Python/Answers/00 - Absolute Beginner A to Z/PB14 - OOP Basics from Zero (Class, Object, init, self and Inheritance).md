# PB14. OOP Basics from Zero (Class, Object, init, self and Inheritance)

**Interview Answer (Simple):**
Object-Oriented Programming (OOP) organizes code around real-world things by bundling data (attributes) and actions (methods) together. Think of a **class** as a house blueprint and an **object** as an actual house built from that blueprint—you can build many houses from one blueprint, each with its own paint color. Using `__init__`, `self`, and inheritance, Python lets you initialize objects cleanly and reuse or customize behavior across related classes.

**Key Points:**
- **Class vs Object:** A `class` defines the template; an `object` (instance) is a concrete item created by calling the class like `dog1 = Dog("Bruno")`.
- **`__init__` and `self`:** `__init__` runs automatically when an object is created to set its starting data; `self` refers to the specific object currently being created or used.
- **Instance vs Class Attributes:** Instance attributes (`self.name`) belong to each individual object, whereas class attributes (defined directly inside the `class` body) are shared by all objects of that class.
- **Methods:** Functions defined inside a class that take `self` as their first parameter so they can read or modify the object's data.
- **Single Inheritance & Method Overriding:** A child class (`class Dog(Animal):`) inherits attributes and methods from a parent class and can override a parent method (or call `super()`) to customize behavior.

**Example:**
```python
class Animal:
    kingdom = "Animalia"                # Class attribute (shared by all instances)

    def __init__(self, name):
        self.name = name                # Instance attribute (unique per object)

    def speak(self):
        return f"{self.name} makes a sound."

# Single inheritance + method overriding
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)          # Reuse parent's __init__
        self.breed = breed

    def speak(self):                    # Overrides Animal.speak()
        return f"{self.name} ({self.breed}) says Woof!"

cat = Animal("Milo")
dog = Dog("Bruno", "Labrador")

print(cat.speak())                      # Output: Milo makes a sound.
print(dog.speak())                      # Output: Bruno (Labrador) says Woof!
print(dog.kingdom)                      # Output: Animalia
```

**Hindi Summary:**
OOP mein **class** ek blueprint (naksha) hoti hai aur **object** us blueprint se bana asli item hota hai. `__init__` object bante hi uski initial values set karta hai aur `self` current object ko represent karta hai; instance attributes har object ke alag hote hain jabki class attributes sabhi objects share karte hain. Inheritance (`class Dog(Animal):`) se child class parent ke features reuse kar sakti hai aur method overriding se unhe apne hisaab se badal sakti hai.
