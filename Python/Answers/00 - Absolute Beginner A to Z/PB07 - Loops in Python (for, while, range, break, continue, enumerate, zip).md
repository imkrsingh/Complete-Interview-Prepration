# PB07. Loops in Python (for, while, range, break, continue, enumerate, zip)

**Interview Answer (Simple):**
Loops let you repeat a block of code without writing it multiple times. A `for` loop iterates over a sequence (like a list, string, or `range(start, stop, step)`), while a `while` loop keeps running as long as a condition stays `True`. Inside loops, `break` exits the loop immediately, `continue` skips to the next iteration, `pass` acts as a do-nothing placeholder, and an optional `else` block after a `for` loop runs only if the loop finished normally without hitting `break`. Python also gives you `enumerate()` to get both index and value, and `zip()` to loop over two or more lists side by side.

**Key Points:**
- **`for` & `range()`:** `range(1, 6, 2)` generates `1, 3, 5` (`stop` is excluded); `for` loops are ideal when you know the collection or count.
- **`while` Loop:** Repeats while a condition is `True`; always update the condition variable inside to avoid an infinite loop.
- **Loop Control (`break`, `continue`, `pass`, `for-else`):** `break` stops the loop early, `continue` skips the current turn, `pass` is an empty placeholder, and `for-else` runs its `else` block only when no `break` occurred.
- **`enumerate()` & `zip()`:** `enumerate(items)` yields `(index, item)` pairs, while `zip(list1, list2)` pairs up elements from multiple sequences.

**Example:**
```python
# for loop with range(start, stop, step)
for num in range(1, 6, 2):
    print(num, end=" ")              # Output: 1 3 5
print()

# while loop with break and continue
count = 0
while count < 5:
    count += 1
    if count == 2:
        continue                     # Skip 2
    if count == 4:
        break                        # Stop loop at 4
    print(count, end=" ")            # Output: 1 3
print()

# for-else and pass
for n in [1, 2, 3]:
    if n == 99:
        break
else:
    print("99 not found!")           # Output: 99 not found!

# enumerate() and zip()
names = ["Ali", "Sara"]
scores = [90, 95]
for idx, name in enumerate(names, start=1):
    print(idx, name)                 # Output: 1 Ali \n 2 Sara

for name, score in zip(names, scores):
    print(f"{name}: {score}")        # Output: Ali: 90 \n Sara: 95
```

**Hindi Summary:**
Kaam ko repeat karne ke liye `for` (sequences aur `range()` ke saath) aur `while` (condition `True` rehne tak) loops use hote hain. Loop control ke liye `break` (loop rokna), `continue` (turn skip karna), `pass` (placeholder), aur `for-else` (jab `break` na chale) kaam aate hain, jabki `enumerate()` index deta hai aur `zip()` do lists ko saath mein loop karta hai.
