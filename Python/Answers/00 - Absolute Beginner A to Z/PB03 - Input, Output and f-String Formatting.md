# PB03. Input, Output and f-String Formatting

**Interview Answer (Simple):**
In Python, `print()` displays output on the screen and `input()` reads text typed by the user. By default, `print()` separates multiple items with a space and ends with a newline, which you can customize using `sep` and `end`. A crucial rule for beginners is that `input()` **always returns a string (`str`)**, even if the user types a number—so you must wrap it with `int()` or `float()` before doing math. For clean output formatting, **f-strings** (`f"..."`) let you embed variables, expressions, and formatting rules like `:.2f` (2 decimal places) directly inside curly braces `{}`.

**Key Points:**
- **`print()` with `sep` and `end`:** `sep` changes what goes between arguments (default `" "`), and `end` changes what is printed at the very end (default `"\n"`).
- **`input()` Always Returns `str`:** Typing `25` into `input()` gives `"25"` (text); convert it with `int(input(...))` or `float(input(...))` for arithmetic.
- **f-Strings (`f"..."`):** Put `f` before quotes and write variables or math inside `{}` (e.g., `f"Total: {price * qty}"`).
- **Number Formatting:** Use `:.2f` inside `{}` to round and display floats to 2 decimal places, or `:,` to add thousand separators (e.g., `{1000000:,}` -> `1,000,000`).

**Example:**
```python
# Customizing print() with sep and end
print("2025", "05", "14", sep="-")          # Output: 2025-05-14
print("Loading", end="... ")
print("Done!")                              # Output: Loading... Done!

# input() always returns a string (simulated here with variables)
raw_age = "20"      # Imagine: raw_age = input("Enter age: ")
age = int(raw_age)  # Convert str to int before doing math

# f-strings with expressions and number formatting
item = "Coffee"
price = 4.5
qty = 3
print(f"Item: {item} | Next year age: {age + 1}")
# Output: Item: Coffee | Next year age: 21

print(f"Total bill: ${price * qty:.2f}")
# Output: Total bill: $13.50
```

**Hindi Summary:**
`print()` screen par output dikhata hai jahan `sep` aur `end` se spacing aur line-ending control kar sakte hain, jabki `input()` user se hamesha string (`str`) leta hai isliye math karne se pehle `int()` ya `float()` mein convert karna zaroori hai. Output ko sundar aur clean dikhane ke liye **f-strings** (`f"{var:.2f}"`) sabse best aur easy tarika hai.
