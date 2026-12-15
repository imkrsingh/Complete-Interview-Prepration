# PB13. File Handling, pathlib, JSON and CSV in Python

**Interview Answer (Simple):**
File handling lets your Python program read data from files and save results back to disk using the built-in `open()` function, ideally inside a `with` block so the file closes automatically even if an error occurs. You choose a mode like `"r"` (read), `"w"` (write/overwrite), `"a"` (append), or `"rb"` (read binary bytes). For clean cross-platform file paths, modern Python uses `pathlib.Path`, and for structured data it provides the built-in `json` and `csv` modules.

**Key Points:**
- **`with open(...)` & Modes:** Always use `with open("file.txt", "r", encoding="utf-8") as f:`—`"r"` reads, `"w"` creates or overwrites, `"a"` appends to the end, and `"rb"` reads raw bytes (for images/PDFs).
- **Reading & Writing Text:** `f.read()` reads the whole file as one string, `f.readline()` reads one line at a time, `f.readlines()` returns a list of lines, and `f.write(text)` writes a string.
- **`pathlib.Path`:** Object-oriented way to build paths with `/` (like `Path("data") / "notes.txt"`), check `.exists()`, and quickly read/write with `.read_text()` or `.write_text()`.
- **JSON (`json` module):** `json.dumps(obj)` / `json.loads(s)` convert between Python dicts/lists and JSON strings; `json.dump(obj, f)` / `json.load(f)` write and read directly from files.
- **CSV (`csv` module):** `csv.reader(f)` reads each row as a list of strings, while `csv.DictReader(f)` reads each row as a dictionary using the header row as keys.

**Example:**
```python
from pathlib import Path
import json
import csv

# 1. pathlib + writing & reading text with 'with open'
file_path = Path("demo_notes.txt")
with open(file_path, "w", encoding="utf-8") as f:
    f.write("Line 1\nLine 2\n")

with open(file_path, "r", encoding="utf-8") as f:
    lines = f.readlines()
print("Lines:", [line.strip() for line in lines])  # Output: Lines: ['Line 1', 'Line 2']

# 2. JSON: dict <-> string and file
data = {"user": "Meera", "score": 95}
json_str = json.dumps(data)
print("JSON string:", json_str)                     # Output: JSON string: {"user": "Meera", "score": 95}
parsed = json.loads(json_str)
print("Parsed user:", parsed["user"])               # Output: Parsed user: Meera

# 3. CSV: reading rows with DictReader
csv_path = Path("scores.csv")
csv_path.write_text("name,score\nAli,88\nSara,92\n", encoding="utf-8")

with open(csv_path, "r", encoding="utf-8", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], "->", row["score"])
# Output:
# Ali -> 88
# Sara -> 92
```

**Hindi Summary:**
Python mein files read/write karne ke liye `with open(path, mode)` use karte hain jisse file apne aap close ho jaati hai (`"r"` read, `"w"` overwrite, `"a"` append, `"rb"` binary). `pathlib.Path` se file paths banana aur check karna aasan hota hai, aur `read()`, `readline()`, `readlines()`, `write()` se text handle hota hai. Structured data ke liye `json` (`loads`/`dumps`, `load`/`dump`) aur `csv` (`reader`, `DictReader`) built-in modules milte hain.
