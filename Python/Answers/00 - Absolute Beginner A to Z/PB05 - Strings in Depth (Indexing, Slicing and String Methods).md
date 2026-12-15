# PB05. Strings in Depth (Indexing, Slicing and String Methods)

**Interview Answer (Simple):**
A string (`str`) is an ordered sequence of characters enclosed in single, double, or triple quotes. You can access individual characters using **indexing** starting from `0` on the left or `-1` from the right, and extract substrings using **slicing** with `[start:stop:step]` (where `stop` is excluded, and `[::-1]` reverses the string). Strings in Python are **immutable**, meaning you cannot change a character in place—any modification creates a brand-new string. Built-in methods like `.strip()`, `.lower()`, `.upper()`, `.replace()`, `.split()`, `.join()`, `.find()`, `.startswith()`, and `.endswith()` make cleaning and processing text effortless.

**Key Points:**
- **Indexing & Slicing:** `s[0]` is the first character, `s[-1]` is the last; `s[start:stop:step]` slices from `start` up to `stop - 1`, and `s[::-1]` reverses the string.
- **Immutability:** Doing `s[0] = "A"` raises a `TypeError`; instead, create a new string using slicing or `.replace()`.
- **Cleaning & Case:** `.strip()` removes outer whitespace, `.lower()` / `.upper()` change case, and `.replace(old, new)` swaps substrings.
- **Splitting, Joining & Searching:** `.split()` breaks a string into a list, `sep.join(list)` glues a list back into a string, `.find()` returns the index (or `-1` if missing), and `.startswith()` / `.endswith()` return `True`/`False`.

**Example:**
```python
text = "  Hello Python  "

# Indexing and Slicing
word = "Python"
print(word[0], word[-1])             # Output: P n
print(word[1:4])                     # Output: yth
print(word[::-1])                    # Output: nohtyP

# Cleaning, Case, and Replacing (strings are immutable, returns new string)
clean = text.strip()
print(clean.lower(), clean.upper())  # Output: hello python HELLO PYTHON
print(clean.replace("Python", "World"))  # Output: Hello World

# Splitting, Joining, and Searching
csv = "red,green,blue"
colors = csv.split(",")
print(colors)                        # Output: ['red', 'green', 'blue']
print(" | ".join(colors))            # Output: red | green | blue

print(clean.find("Python"))          # Output: 6
print(clean.startswith("Hello"))     # Output: True
print(clean.endswith("Java"))        # Output: False
```

**Hindi Summary:**
String characters ki ek ordered sequence hoti hai jisme `0` se positive aur `-1` se negative indexing hoti hai, aur `[start:stop:step]` (jaise `[::-1]` reverse karne ke liye) se slicing ki jaati hai. Strings **immutable** hoti hain (direct change nahi hoti), aur `.strip()`, `.lower()`, `.replace()`, `.split()`, `.join()`, `.find()`, `.startswith()`, `.endswith()` jaise methods se text ko easily process kiya jaata hai.
