# PB10. Dictionaries in Depth (Methods, Looping, defaultdict and Counter)

**Interview Answer (Simple):**
A dictionary in Python stores data as `key: value` pairs inside curly braces `{}`, just like a real-world dictionary where you look up a word (key) to find its meaning (value). Keys must be unique and immutable (like strings, numbers, or tuples), and lookups are extremely fast. Beyond basic dictionaries, Python's `collections` module offers `defaultdict` to automatically initialize missing keys and `Counter` to count item frequencies in a single line.

**Key Points:**
- **Safe Lookup (`d[key]` vs `d.get(key, default)`):** `d[key]` crashes with a `KeyError` if the key does not exist, while `d.get(key, default)` safely returns `None` or your chosen fallback value.
- **Looping (`keys()`, `values()`, `items()`):** Iterate over keys with `d.keys()`, values with `d.values()`, or both key and value together with `for k, v in d.items():`.
- **Updating & Removing (`update()`, `pop()`, `setdefault()`):** `update()` merges another dictionary into `d`, `pop(key)` removes and returns a key's value, and `setdefault(key, default)` inserts `default` only if `key` is not already present.
- **`collections.defaultdict`:** A dictionary subclass that takes a factory function (like `list` or `int`) so accessing a missing key automatically creates a default value instead of raising `KeyError`.
- **`collections.Counter`:** Automatically counts how many times each element appears in a list or string and provides handy methods like `.most_common(n)`.

**Example:**
```python
from collections import defaultdict, Counter

# Key-value pairs and safe lookup
student = {"name": "Asha", "age": 21}
print(student["name"])                  # Output: Asha
print(student.get("grade", "N/A"))      # Output: N/A

# update, setdefault, pop, and looping
student.update({"age": 22, "city": "Pune"})
student.setdefault("grade", "A")        # Adds 'grade': 'A' since it's missing
removed_city = student.pop("city")
print("Popped:", removed_city)          # Output: Popped: Pune

for k, v in student.items():
    print(f"{k} -> {v}")
# Output:
# name -> Asha
# age -> 22
# grade -> A

# defaultdict: group words by first letter without checking if key exists
grouped = defaultdict(list)
for word in ["apple", "ant", "ball"]:
    grouped[word[0]].append(word)
print(dict(grouped))                    # Output: {'a': ['apple', 'ant'], 'b': ['ball']}

# Counter: count frequencies easily
counts = Counter("banana")
print(counts)                           # Output: Counter({'a': 3, 'n': 2, 'b': 1})
print(counts.most_common(1))            # Output: [('a', 3)]
```

**Hindi Summary:**
Dictionary `{}` data ko `key: value` pairs mein store karti hai; `d[key]` missing key par `KeyError` deta hai jabki `d.get(key, default)` safely default value return karta hai. `keys()`, `values()`, aur `items()` se loop karna aasan hota hai, aur `update()`, `pop()`, `setdefault()` se dictionary manage hoti hai. Counting ke liye `Counter` aur missing keys ko auto-initialize karne ke liye `defaultdict` bahut useful tools hain.
