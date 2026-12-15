# PP06. Logging, Profiling and Debugging Memory Leaks in Python

**Interview Answer (Simple):**
In production Python services, you replace `print()` with the built-in `logging` module (or `structlog`) configured with log levels, structured JSON formatting, and correlation/request IDs so logs are searchable in tools like ELK or Datadog. To diagnose **CPU bottlenecks**, you use `cProfile` (deterministic profiler) or sampling profilers like `py-spy` (low-overhead, attaches to live production PIDs without restarting). To debug **memory leaks**—which in Python usually happen due to unbounded global caches, lingering references in closures/callbacks, or reference cycles with `__del__`—you use `tracemalloc` to snapshot and compare memory allocations by file/line, and `gc` / `objgraph` to inspect what objects are still alive.

**Key Points:**
- **Structured Logging:** Use `logging.getLogger(__name__)`, never `print()`. Log JSON in production with `request_id`, `user_id`, and `duration_ms`; use `logger.exception()` inside `except` blocks to capture stack traces.
- **CPU Profiling:**
  - `cProfile` + `pstats`: Great in dev/staging to find functions with high `cumtime` or `tottime`.
  - `py-spy`: Sampling profiler for production (`py-spy top --pid <PID>` or flamegraphs) with near-zero overhead.
- **Memory Leak Debugging:**
  - `tracemalloc`: Built-in module to take two snapshots (`snap1`, `snap2`) and run `snap2.compare_to(snap1, 'lineno')` to pinpoint where memory is growing.
  - Common culprits: Growing `dict`/`list` globals, `@lru_cache` without `maxsize`, unclosed file/DB handles, or circular references.

**Example:**
```python
import logging
import tracemalloc
import cProfile
import pstats
import io

# 1. Structured-style logging setup
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(name)s | %(message)s",
)
logger = logging.getLogger("app.worker")
logger.info("Service started", extra={"env": "prod"})

# 2. Memory leak detection with tracemalloc
tracemalloc.start()
leaked_cache = []

snap1 = tracemalloc.take_snapshot()
for i in range(10000):
    leaked_cache.append("x" * 100)  # Simulated growing global list
snap2 = tracemalloc.take_snapshot()

top_stats = snap2.compare_to(snap1, "lineno")
print("Top memory growth:", top_stats[0])
tracemalloc.stop()

# 3. Quick CPU profiling with cProfile
def compute():
    return sum(i * i for i in range(50000))

pr = cProfile.Profile()
pr.enable()
compute()
pr.disable()

s = io.StringIO()
pstats.Stats(pr, stream=s).sort_stats("tottime").print_stats(3)
print(s.getvalue().splitlines()[0:6])
```

**Hindi Summary:**
Production mein `print()` ki jagah **`logging`** (structured JSON + request IDs) use karte hain. CPU slowness pakadne ke liye dev mein **`cProfile`** aur live production mein **`py-spy`** (flamegraphs) best hain. Memory leak (jaise unbounded global cache ya lingering references) dhoondhne ke liye built-in **`tracemalloc`** se do snapshots compare karke exact file aur line number mil jaata hai jahan memory badh rahi hai.
