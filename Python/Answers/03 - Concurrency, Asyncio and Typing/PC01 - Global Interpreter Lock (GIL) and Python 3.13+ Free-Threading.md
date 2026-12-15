# PC01. Global Interpreter Lock (GIL) and Python 3.13+ Free-Threading

**Interview Answer (Simple):**
The Global Interpreter Lock (GIL) is a mutex in CPython that allows only one thread to execute Python bytecode at a time, protecting CPython's reference-counting memory management from race conditions. Because of the GIL, CPU-bound multithreaded Python programs cannot achieve true parallelism across multiple CPU cores, though I/O-bound threads still run concurrently since CPython releases the GIL during blocking I/O and many C extensions (like NumPy). Starting in Python 3.13 (PEP 703), CPython introduced an experimental free-threaded build (`python3.13t` / `--disable-gil`) that removes the GIL using biased reference counting and fine-grained per-object locks, enabling true multi-core CPU parallelism with threads.

**Key Points:**
- **Why GIL Exists:** CPython uses reference counting (`Py_INCREF`/`Py_DECREF`) for memory management; without a lock, concurrent threads mutating reference counts would cause memory corruption or leaks.
- **Impact on Workloads:** I/O-bound tasks (network calls, disk reads) benefit from threading because the GIL is released while waiting, whereas CPU-bound tasks (heavy math, loops) are serialized on one core under the standard GIL.
- **Bypassing the GIL:** Traditionally achieved via `multiprocessing` (separate processes, each with its own GIL) or C/Cython/Rust extensions that release the GIL (`Py_BEGIN_ALLOW_THREADS`).
- **Python 3.13+ Free-Threading (PEP 703):** Optional no-GIL build (`sys._is_gil_enabled()`) using deferred/biased reference counting, stop-the-world GC pauses, and per-object locking, though single-threaded code has a small overhead and C extensions must declare thread safety.

**Example:**
```python
import sys
import threading
import time

def cpu_work(n: int) -> int:
    total = 0
    for i in range(n):
        total += i * i
    return total

# Check if GIL is enabled (Python 3.13+ exposes sys._is_gil_enabled)
if hasattr(sys, "_is_gil_enabled"):
    print("GIL enabled:", sys._is_gil_enabled())

start = time.perf_counter()
t1 = threading.Thread(target=cpu_work, args=(10_000_000,))
t2 = threading.Thread(target=cpu_work, args=(10_000_000,))
t1.start(); t2.start()
t1.join(); t2.join()
print(f"2 threads elapsed: {time.perf_counter() - start:.2f}s")
# Standard CPython (GIL on): ~same or slower than sequential on 1 core
# Free-threaded build (python3.13t -X gil=0): ~2x faster across 2 CPU cores
```

**Hindi Summary:**
GIL ek lock hai jo CPython mein ek time par sirf ek hi thread ko Python bytecode execute karne deta hai, taaki reference counting safe rahe. Isliye CPU-bound tasks mein threads parallel nahi chal paate, jabki I/O-bound tasks mein GIL release ho jaata hai. Python 3.13+ mein experimental free-threaded build (`--disable-gil`) aaya hai jo GIL hata kar true multi-core threading allow karta hai.
