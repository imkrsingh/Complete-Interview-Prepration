# PB08. Lists in Depth (Indexing, Slicing, Methods and Nested Lists)

**Interview Answer (Simple):**
A list in Python is an ordered, changeable (mutable) collection that can hold multiple items inside square brackets `[]`, such as numbers, strings, or even a mix of types. Every item in a list has a position number called an index, starting from `0` for the first item and `-1` for the last item, and you can extract portions using slicing (`list[start:stop:step]`). Python provides built-in methods to add, remove, sort, and reverse items in place, and you can even place lists inside another list to create a 2D table or grid.

**Key Points:**
- **Creating, Indexing & Slicing:** Create lists with `[]` or `list()`. Access single items via `nums[0]` or `nums[-1]`, and slice sublists with `nums[1:4]` (excludes index 4) or `nums[::-1]` (reversed copy).
- **Adding Items (`append`, `extend`, `insert`):** `append(x)` adds one item at the end, `extend(iterable)` adds every element from another list/iterable, and `insert(i, x)` places an item at index `i`.
- **Removing Items (`pop`, `remove`, `clear`):** `pop(i)` removes and returns the item at index `i` (defaults to the last item), `remove(x)` deletes the first matching value `x`, and `clear()` empties the entire list.
- **Sorting & Reversing (`sort()` vs `sorted()`, `reverse()`):** `nums.sort()` modifies the original list in place and returns `None`, whereas `sorted(nums)` returns a brand-new sorted list without changing the original; `nums.reverse()` reverses the list in place.
- **Nested 2D Lists:** A list of lists (like `matrix = [[1, 2], [3, 4]]`) represents rows and columns, accessed with two indices such as `matrix[row][col]`.

**Example:**
```python
# Creating, indexing, and slicing
fruits = ["apple", "banana", "cherry", "date"]
print(fruits[0], fruits[-1])     # Output: apple date
print(fruits[1:3])               # Output: ['banana', 'cherry']

# Adding and removing items
fruits.append("elderberry")      # ['apple', 'banana', 'cherry', 'date', 'elderberry']
fruits.insert(1, "apricot")      # ['apple', 'apricot', 'banana', 'cherry', 'date', 'elderberry']
fruits.extend(["fig", "grape"])
removed = fruits.pop()           # Removes 'grape'
fruits.remove("banana")
print(removed, len(fruits))      # Output: grape 6

# sort() vs sorted() and reverse()
nums = [4, 1, 3, 2]
new_sorted = sorted(nums)
print("Original:", nums, "New:", new_sorted)  # Output: Original: [4, 1, 3, 2] New: [1, 2, 3, 4]

nums.sort(reverse=True)
print("In-place desc:", nums)    # Output: In-place desc: [4, 3, 2, 1]

nums.reverse()
print("Reversed:", nums)         # Output: Reversed: [1, 2, 3, 4]

nums.clear()
print("Cleared:", nums)          # Output: Cleared: []

# Nested 2D list (rows and columns)
grid = [[10, 20], [30, 40]]
print("Row 1, Col 0:", grid[1][0])  # Output: Row 1, Col 0: 30
```

**Hindi Summary:**
List Python mein ek ordered aur changeable container hai jo `[]` ke andar multiple values store karta hai, jahan index `0` se start hota hai aur `-1` last item ko point karta hai. `append`, `extend`, `insert` se items add hote hain, `pop`, `remove`, `clear` se delete hote hain, aur `sort()` original list ko badalta hai jabki `sorted()` ek nayi sorted list deta hai. List ke andar list rakh kar hum 2D grid ya matrix bhi bana sakte hain.
