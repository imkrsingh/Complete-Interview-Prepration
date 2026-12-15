# PF10. Regular Expressions (re Module - match, search, findall, sub)

**Interview Answer (Simple):**
Python's built-in `re` module provides regular expression support for pattern matching, searching, extracting, and replacing text. The four most common functions are `re.match()` (checks only at the **beginning** of the string), `re.search()` (finds the **first** match anywhere in the string), `re.findall()` (returns a **list** of all non-overlapping matches), and `re.sub()` (replaces matches with a new string or function output). Always use raw strings (`r"..."`) for regex patterns so backslashes like `\d` or `\b` aren't interpreted by Python's string literal parser.

**Key Points:**
- **`re.match(pattern, text)`:** Anchored at index `0`—returns a `Match` object if the start of `text` matches, otherwise `None` (often confused with `re.search`).
- **`re.search(pattern, text)`:** Scans the entire string and returns the first `Match` object found (use `.group()`, `.span()`, `.groups()`), or `None`.
- **`re.findall(pattern, text)`:** Returns a list of all matched substrings (or tuples of captured groups if parentheses `(...)` are used); for memory-efficient iteration, use `re.finditer()`.
- **`re.sub(pattern, repl, text)`:** Replaces all matches (or up to `count` matches) with `repl` (a string with backreferences like `\1`, or a callable taking a `Match`).
- **`re.compile(pattern)` & Flags:** Pre-compiling a regex reuses the compiled state machine when matched repeatedly in loops; common flags include `re.IGNORECASE` (`re.I`), `re.MULTILINE` (`re.M`), and `re.DOTALL` (`re.S`).

**Example:**
```python
import re

text = "Order #1042 placed on 2026-04-10, total $49.50; Order #1043 on 2026-04-11."

# 1. re.match() only checks the start of the string
print(re.match(r"Order #\d+", text))   # <re.Match ... match='Order #1042'>
print(re.match(r"\d{4}", text))        # None (doesn't start with 4 digits)

# 2. re.search() finds the first match anywhere
m = re.search(r"(\d{4})-(\d{2})-(\d{2})", text)
if m:
    print(m.group(0), m.groups())      # 2026-04-10 ('2026', '04', '10')

# 3. re.findall() extracts all matches
order_ids = re.findall(r"#(\d+)", text)
print(order_ids)                       # ['1042', '1043']

# 4. re.sub() masks or transforms matches
masked = re.sub(r"\$\d+\.\d{2}", "$XX.XX", text)
print(masked)

# 5. re.compile() for repeated use
email_re = re.compile(r"^[\w.-]+@[\w.-]+\.\w+$", re.IGNORECASE)
print(bool(email_re.match("User.Name@Example.COM")))  # True
```

**Hindi Summary:**
Python ka `re` module text pattern matching ke liye use hota hai: `re.match()` sirf string ke **start** mein check karta hai, `re.search()` poori string mein **pehla** match dhoondhta hai, `re.findall()` **saare** matches ki list deta hai, aur `re.sub()` matches ko replace karta hai. Patterns hamesha raw string `r"..."` mein likhne chahiye taaki backslashes escape na hon.