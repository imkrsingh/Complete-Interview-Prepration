# PP14. More Python Coding Problems (Palindrome, Anagram, Fibonacci, File Word Count)

**Interview Answer (Simple):**
These four classic interview problems test string normalization, hash-map frequency counting, iterative/space-optimized dynamic programming, and streaming file I/O. For **Palindrome**, use two pointers on cleaned alphanumeric characters in O(n) time and O(1) extra space (or slicing `s == s[::-1]` for simple strings). For **Anagram**, compare character counts with `collections.Counter` in O(n) time instead of sorting in O(n log n). For **Fibonacci**, use an iterative loop with two variables (`a, b = b, a + b`) in O(n) time and O(1) space. For **File Word Count**, stream the file line-by-line rather than calling `.read()` on huge files so memory stays bounded.

**Key Points:**
- **Palindrome:** Normalize case/non-alphanumerics if needed (`isalnum()`), then compare from both ends with `left`/`right` pointers (O(n) time, O(1) space).
- **Anagram:** Early-exit if `len(s1) != len(s2)`, then compare `Counter(s1) == Counter(s2)` (O(n) time, O(k) space where k is alphabet size).
- **Fibonacci:** Iterative `a, b = 0, 1` avoids naive recursion's O(2^n) blowup and recursion-depth limits; use a generator (`yield a`) for lazy sequences.
- **File Word Count:** Iterate `for line in f:` and update `Counter(line.lower().split())` to handle multi-GB files without running out of RAM.

**Example:**
```python
from collections import Counter
import io

# 1. Palindrome (ignoring case and non-alphanumeric characters)
def is_palindrome(text: str) -> bool:
    left, right = 0, len(text) - 1
    while left < right:
        while left < right and not text[left].isalnum():
            left += 1
        while left < right and not text[right].isalnum():
            right -= 1
        if text[left].lower() != text[right].lower():
            return False
        left += 1
        right -= 1
    return True

# 2. Anagram check in O(n)
def is_anagram(s1: str, s2: str) -> bool:
    return len(s1) == len(s2) and Counter(s1) == Counter(s2)

# 3. Fibonacci (O(n) time, O(1) space)
def fibonacci(n: int) -> int:
    if n < 0:
        raise ValueError("n must be non-negative")
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

# 4. Streaming File Word Count (works on any file-like stream)
def count_words(file_obj) -> Counter:
    counts = Counter()
    for line in file_obj:
        counts.update(line.lower().split())
    return counts

fake_file = io.StringIO("Python is fast\nPython is clean\n")
print("Palindrome:", is_palindrome("A man, a plan, a canal: Panama"))
print("Anagram:", is_anagram("listen", "silent"))
print("Fibonacci(7):", fibonacci(7))
print("Top words:", count_words(fake_file).most_common(2))
# Output:
# Palindrome: True
# Anagram: True
# Fibonacci(7): 13
# Top words: [('python', 2), ('is', 2)]
```

**Hindi Summary:**
Interviews mein ye chaar problems optimal time aur space complexity ke liye pooche jaate hain: **Palindrome** ke liye two-pointer technique (O(n) time, O(1) space), **Anagram** ke liye sorting ke bajay `Counter` (O(n) time), **Fibonacci** ke liye recursive calls ke bajay iterative `a, b = b, a + b` (O(1) space), aur **File Word Count** ke liye poori file ek saath load karne ke bajay line-by-line streaming iteration use karni chahiye.
