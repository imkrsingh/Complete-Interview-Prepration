# PF04. Shallow Copy vs Deep Copy (copy vs deepcopy)

**Interview Answer (Simple):**
A **shallow copy** (`copy.copy()`, `list.copy()`, or slicing `[:]`) creates a new outer container object, but inserts references to the *same* nested inner objects as the original. Consequently, mutating a nested mutable element (like an inner list) in the copy also affects the original. A **deep copy** (`copy.deepcopy()`) recursively clones the outer container *and* all nested objects inside it, producing a completely independent copy where changes in one never affect the other.

**Key Points:**
- **Assignment (`b = a`):** Not a copy at all—both names point to the exact same object.
- **Shallow Copy (`copy.copy(a)`):** New outer object, shared inner references. Fast and memory-efficient when elements are immutable or not mutated.
- **Deep Copy (`copy.deepcopy(a)`):** Recursively copies every nested object and handles cyclic references via an internal `memo` dictionary.
- **Performance Trade-off:** `deepcopy` is significantly slower and uses more memory for large nested structures.

**Example:**
```python
import copy

original = [[1, 2], [3, 4]]

# 1. Assignment (alias)
alias = original

# 2. Shallow copy
shallow = copy.copy(original)  # or original.copy() / original[:]
shallow.append([5, 6])         # Does NOT affect original
shallow[0][0] = 99             # DOES affect original!
print("After shallow edit:", original)  # [[99, 2], [3, 4]]

# 3. Deep copy
deep = copy.deepcopy(original)
deep[0][0] = 777               # Does NOT affect original
print("Original:", original)   # [[99, 2], [3, 4]]
print("Deep:", deep)           # [[777, 2], [3, 4]]
```

**Hindi Summary:**
Shallow copy naya outer container banata hai lekin andar ke nested objects ka reference share karta hai—matlab inner list change karne par original bhi change hoga. Deep copy (`copy.deepcopy`) saare nested objects ko recursively copy karta hai, jisse original aur copy completely independent rehte hain.
