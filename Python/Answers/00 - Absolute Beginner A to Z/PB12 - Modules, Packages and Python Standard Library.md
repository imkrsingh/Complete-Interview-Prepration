# PB12. Modules, Packages and Python Standard Library

**Interview Answer (Simple):**
A module in Python is simply any `.py` file containing functions, classes, or variables that you can reuse in another file using `import`. A package is a folder containing multiple related modules (and typically an `__init__.py` file) to organize larger projects cleanly. Python also ships with a rich "batteries-included" Standard Library—built-in modules for math, random numbers, dates, files, and regular expressions—so you don't have to write common tools from scratch.

**Key Points:**
- **Import Styles:** Use `import math` to load the whole module, `from math import sqrt` to load one item, and `import datetime as dt` to give it a short alias.
- **`if __name__ == "__main__":` Guard:** Ensures code inside this block only runs when the file is executed directly, not when it is imported by another script.
- **Creating Your Own Module & Package:** Save `def add(a, b): return a + b` in `my_math.py` and run `import my_math` from another file in the same folder; group multiple `.py` files inside a folder (with `__init__.py`) to form a package.
- **Key Standard Library Modules:** `math` (square roots, pi), `random` (random choices/numbers), `datetime` (dates and times), `os` (OS/environment operations), `pathlib` (modern file paths), and `re` (regex pattern matching).

**Example:**
```python
import math
import random
import datetime as dt
from pathlib import Path
import os
import re

# math & random
print("Sqrt of 16:", math.sqrt(16))             # Output: Sqrt of 16: 4.0
print("Pick:", random.choice(["red", "blue"]))  # Output: Pick: red (or blue)

# datetime
today = dt.date.today()
print("Year:", today.year)                      # Output: Year: 2026 (current year)

# os & pathlib
print("Current folder:", Path.cwd().name)       # Output: Current folder: <your_folder_name>
print("OS name:", os.name)                      # Output: OS name: nt (on Windows) or posix

# re (regular expressions)
match = re.search(r"\d+", "Order #425")
print("Found digits:", match.group())           # Output: Found digits: 425

# Guard so test code doesn't run on import
def helper():
    return "Reusable helper"

if __name__ == "__main__":
    print(helper())                             # Output: Reusable helper
```

**Hindi Summary:**
Python mein koi bhi `.py` file ek module hoti hai jise `import` ya `from ... import ... as ...` se dusri file mein reuse kiya ja sakta hai, aur modules ke folder ko package kehte hain. `if __name__ == "__main__":` ensure karta hai ki script ka main code sirf direct run karne par chale, import karne par nahi. Python ki Standard Library mein `math`, `random`, `datetime`, `os`, `pathlib`, aur `re` jaise built-in modules pehle se available hote hain.
