# PP15. Classic Python Coding Drills (Prime Number, Star Pattern, Capital Letters in File, Common Elements)

**Interview Answer (Simple):**
Beginner and mid-level Python rounds frequently test small practical scripts: checking **prime numbers** in $O(\sqrt{n})$, printing **star triangle patterns**, finding **common elements** between two lists using set intersection, and **counting uppercase characters in a file** using `with open()` and `isupper()`. Writing these cleanly with Pythonic idioms (`sum()`, generators, `set` intersection) shows fluency.

**Key Points:**
- **Prime Number:** Only check divisors from `2` up to `int(n ** 0.5)`—no need to check up to `n`.
- **Common Elements:** Convert lists to `set` (`set(a) & set(b)`) for $O(n + m)$ intersection.
- **Count Capital Letters in File:** Stream lines with `with open(...)` and `sum(1 for line in f for ch in line if ch.isupper())` in $O(1)$ memory.
- **Star Triangle:** String multiplication (`"*" * i`) makes pattern printing a 2-line loop.

**Example:**
```python
# 1. Prime Check — O(sqrt(n))
def is_prime(n: int) -> bool:
    if n < 2:
        return False
    return all(n % i != 0 for i in range(2, int(n ** 0.5) + 1))

# 2. Star Triangle Pattern
def star_triangle(rows: int) -> None:
    for i in range(1, rows + 1):
        print(" " * (rows - i) + "* " * i)

# 3. Common Elements Between Two Lists
def common_elements(a: list[int], b: list[int]) -> list[int]:
    return list(set(a) & set(b))

# 4. Count Capital Letters in a File (memory-safe)
def count_capitals(filepath: str) -> int:
    with open(filepath, "r", encoding="utf-8") as f:
        return sum(1 for line in f for ch in line if ch.isupper())

print(is_prime(29))                     # True
print(common_elements([1, 2, 3], [2, 3, 4]))  # [2, 3]
star_triangle(3)
```

**Hindi Summary:**
Prime check ke liye `sqrt(n)` tak loop chalayein, common elements ke liye `set(a) & set(b)` use karein, star pattern ke liye string multiplication (`"*" * i`), aur file mein capital letters count karne ke liye `with open()` + `ch.isupper()` use karein.