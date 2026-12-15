# PP12. NumPy and Pandas Essentials (Arrays vs Lists and DataFrames)

**Interview Answer (Simple):**
**NumPy** provides `ndarray`—a fixed-type, contiguous-memory, multi-dimensional array implemented in C—making numerical operations 10x–100x faster and far more memory-efficient than Python `list`s through **vectorization** (operating on whole arrays without Python `for` loops) and **broadcasting**. **Pandas** is built on top of NumPy and provides labeled 1D **`Series`** and 2D **`DataFrame`** structures (like in-memory SQL tables/spreadsheets) for data cleaning, filtering, grouping (`groupby`), joining (`merge`), and handling missing values (`NaN`). In interviews, emphasize that Python lists store pointers to heterogeneous objects, whereas NumPy arrays store homogeneous raw values contiguously for CPU cache locality and SIMD execution.

**Key Points:**
- **NumPy `ndarray` vs Python `list`:** `list` is dynamic and heterogeneous (stores object references, high memory overhead); `ndarray` is homogeneous, fixed-type (`int64`, `float32`), contiguous in memory, and supports vectorized math (`a * 2 + b`).
- **Broadcasting:** NumPy automatically expands compatible smaller arrays during arithmetic (e.g., adding a 1D bias vector to every row of a 2D matrix) without copying data.
- **Pandas `DataFrame` & `Series`:** Ideal for tabular data—use `.loc[]` (label-based) vs `.iloc[]` (integer-position-based), `.isna().fillna()`, `.groupby().agg()`, and `.merge()`.
- **Performance Rule:** Avoid iterating row-by-row with `.iterrows()` or Python `for` loops; prefer vectorized NumPy/Pandas operations or `.apply()` only when vectorization is not possible.

**Example:**
```python
# NumPy & Pandas core patterns (with runnable stdlib-compatible demonstration)

# --- NumPy vectorized & broadcasting pattern (pip install numpy) ---
# import numpy as np
# prices = np.array([100.0, 200.0, 300.0])
# discounted = prices * 0.9          # Vectorized: no Python loop
# matrix = np.array([[1, 2], [3, 4]])
# shifted = matrix + np.array([10, 20])  # Broadcasting across rows

# --- Pandas DataFrame pattern (pip install pandas) ---
# import pandas as pd
# df = pd.DataFrame({
#     "dept": ["Eng", "Eng", "Sales", "Sales"],
#     "salary": [120, 140, 90, None],
# })
# df["salary"] = df["salary"].fillna(df["salary"].median())
# avg_by_dept = df.groupby("dept")["salary"].mean()

# Runnable Python demonstration of array vs list memory & vectorization concept:
from array import array
import sys

py_list = list(range(1000))
typed_array = array("q", range(1000))  # Contiguous 64-bit ints (like NumPy's int64 buffer)

# Contiguous typed storage is significantly smaller than a list of PyObject pointers
print("Python list bytes:", sys.getsizeof(py_list))
print("Contiguous int64 array bytes:", sys.getsizeof(typed_array))

# Vectorized-style transformation vs manual aggregation
rows = [
    {"dept": "Eng", "salary": 120},
    {"dept": "Eng", "salary": 140},
    {"dept": "Sales", "salary": 90},
]
eng_salaries = [r["salary"] for r in rows if r["dept"] == "Eng"]
print("Eng avg salary:", sum(eng_salaries) / len(eng_salaries))
# Output:
# Python list bytes: 8056
# Contiguous int64 array bytes: 8080  (without 1000 separate PyObject allocations of ~28B each!)
# Eng avg salary: 130.0
```

**Hindi Summary:**
**NumPy** ka `ndarray` contiguous memory mein same data type ke values store karta hai aur C-level **vectorization** aur **broadcasting** ke through Python `list` se kaafi fast aur memory-efficient hota hai. **Pandas** NumPy ke upar bana hai aur labeled tabular data ke liye `Series` aur `DataFrame` deta hai, jisse filtering, missing values (`fillna`), `groupby`, aur `merge` jaise SQL-like operations bina loops ke fast tarike se kiye ja sakte hain.
