# PO02. Generators, Iterators and yield vs return

**Interview Answer (Simple):**
An iterator is any object implementing `__iter__()` and `__next__()`, raising `StopIteration` when exhausted. A generator is a simpler way to create an iterator using a function with `yield` (or a generator expression `(x for x in ...)`), which pauses execution and saves its local state between calls instead of computing everything upfront. While `return` terminates a function immediately and sends back a single value, `yield` produces a value lazily and suspends the function until the next item is requested. Because generators produce items one at a time, they use $O(1)$ memory and are ideal for large files, streams, and data pipelines.

**Key Points:**
- **Iterable vs Iterator:** An iterable (like `list`, `str`) has `__iter__()` and returns an iterator; an iterator has both `__iter__()` (returns `self`) and `__next__()`.
- **`yield` vs `return`:** `return` exits the function and destroys local state; `yield` pauses the function, preserves local variables and instruction pointer, and resumes on `next()`.
- **Lazy evaluation & memory:** A list comprehension `[x * 2 for x in range(10**7)]` allocates the entire list in RAM, whereas `(x * 2 for x in range(10**7))` computes each item on demand.
- **Single-use:** Generators are exhausted after one full pass; to iterate again, you must create a new generator.

**Example:**
```python
def read_chunks(data: list[int], size: int):
    """Generator yielding fixed-size chunks lazily."""
    for i in range(0, len(data), size):
        yield data[i : i + size]


gen = read_chunks([1, 2, 3, 4, 5], 2)
print(next(gen))  # [1, 2]
print(next(gen))  # [3, 4]
print(list(gen))  # [[5]] (remaining items; generator is now exhausted)
print(list(gen))  # []

# Custom Iterator class equivalent for comparison
class CountDown:
    def __init__(self, start: int):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        val = self.current
        self.current -= 1
        return val

print(list(CountDown(3)))  # [3, 2, 1]
```

**Hindi Summary:**
Iterator wo object hai jisme `__iter__()` aur `__next__()` hota hai, aur generator `yield` keyword se iterator banane ka aasan tareeqa hai. `return` function ko khatam kar deta hai, jabki `yield` value dekar function ko pause karta hai aur state yaad rakhta hai. Isse lazy evaluation milti hai aur huge data par bhi memory $O(1)$ rehti hai.
