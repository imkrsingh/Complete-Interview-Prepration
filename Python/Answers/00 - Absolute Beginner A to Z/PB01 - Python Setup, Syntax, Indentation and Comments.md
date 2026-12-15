# PB01. Python Setup, Syntax, Indentation and Comments

**Interview Answer (Simple):**
Python is a high-level, interpreted, beginner-friendly programming language known for its clean, English-like syntax. You can install it from python.org (making sure to check "Add Python to PATH" on Windows) and run code either interactively in the REPL (typing `python` in the terminal for quick line-by-line testing) or by saving a `.py` file and running `python script.py`. Unlike languages like C++ or Java that use curly braces `{}` to group code blocks, Python uses **indentation** (typically 4 spaces) to define which statements belong together. Comments start with `#` for single lines and are completely ignored by Python, helping humans explain what the code does.

**Key Points:**
- **What Python Is & Setup:** An interpreted, dynamically typed language; install from python.org and verify with `python --version` in your terminal.
- **REPL vs `.py` Files:** The REPL (Read-Eval-Print Loop) runs one command at a time for quick experiments, whereas `.py` files store reusable programs executed with `python filename.py`.
- **Indentation Matters:** Python enforces 4-space indentation to group code blocks (like inside `if` or `for`); inconsistent spacing causes an `IndentationError`.
- **Comments:** Use `#` for single-line comments and consecutive `#` lines (or triple-quoted docstrings `"""..."""` inside functions/modules) for multi-line explanations.

**Example:**
```python
# This is a single-line comment — Python ignores it completely

# Multi-line explanation:
# We define a variable and check a condition using 4-space indentation
# instead of curly braces {}.
name = "Aarav"

if name == "Aarav":
    print("Welcome to Python!")  # Indented 4 spaces inside the if-block
    print("Indentation keeps code clean.")

# Output:
# Welcome to Python!
# Indentation keeps code clean.
```

**Hindi Summary:**
Python ek simple aur English jaisi readable programming language hai jise aap `python.org` se install karke terminal mein `python` (REPL) ya `.py` file ke through chala sakte hain. Ismein `{}` curly braces ki jagah **indentation** (4 spaces) ka use hota hai code blocks dikhane ke liye, aur `#` se comments likhe jaate hain jo code ko explain karne ke kaam aate hain.
