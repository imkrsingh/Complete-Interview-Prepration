# PF06. Comprehensions (List, Dict, Set) vs Generator Expressions

**Interview Answer (Simple):**
Comprehensions (`[x for x in ...]`, `{k: v for ...}`, `{x for ...}`) are concise, Pythonic constructs that evaluate **eagerly**, building and storing the entire resulting collection in memory at once. A **generator expression** (`(x for x in ...)`) uses the same syntax with parentheses, but evaluates **lazily**—it returns a generator iterator that yields one item at a time on demand without storing the whole sequence in memory. Use comprehensions when you need random access, multiple passes, or `len()`, and use generator expressions when processing large datasets or streaming pipelines where memory efficiency matters.

**Key Points:**
- **Eager vs Lazy:** List/dict/set comprehensions allocate the full result immediately (`O(n)` memory); generator expressions allocate `O(1)` memory and compute items on `next()`.
- **Single-Pass Exhaustion:** A generator can only be iterated once; once exhausted, it raises `StopIteration`. A comprehension result can be reused and indexed.
- **Performance:** Comprehensions are generally faster than equivalent `for` + `.append()` loops in Python because the loop runs in C inside `LIST_APPEND`.
- **Syntax Shortcut:** When a generator expression is the sole argument to a function like `sum(x*x for x in range(10))`, extra parentheses are not needed.

**Example:**
```python
import sys

# List comprehension (eager - stores all 1M ints in memory)
sq_list = [x * x for x in range(1_000_000)]

# Generator expression (lazy - O(1) memory)
sq_gen = (x * x for x in range(1_000_000))

print("List bytes:", sys.getsizeof(sq_list))  # ~8 MB
print("Gen bytes:", sys.getsizeof(sq_gen))    # ~200 bytes

# Dict & Set comprehensions
word_len = {w: len(w) for w in ["python", "java", "go"]}
unique_mods = {x % 3 for x in range(10)}
print(word_len)     # {'python': 6, 'java': 4, 'go': 2}
print(unique_mods)  # {0, 1, 2}

# Passing generator directly to sum()
total = sum(x * x for x in range(5))  # 0 + 1 + 4 + 9 + 16 = 30
print(total)
```

**Hindi Summary:**
List, dict aur set comprehensions **eager** hote hain—wo poora result ek saath memory mein banate hain. Generator expression `(x for x in ...)` **lazy** hota hai aur ek baar mein ek hi value yield karta hai (`O(1)` memory), jo bade data streams ke liye best hai, lekin use sirf ek baar iterate kiya ja sakta hai.
