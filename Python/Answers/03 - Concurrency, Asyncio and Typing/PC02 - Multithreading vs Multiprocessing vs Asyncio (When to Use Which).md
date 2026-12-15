# PC02. Multithreading vs Multiprocessing vs Asyncio (When to Use Which)

**Interview Answer (Simple):**
Python offers three main concurrency models: `threading` (OS threads sharing memory, limited by the GIL for CPU work), `multiprocessing` (separate OS processes with independent memory and GILs), and `asyncio` (single-threaded cooperative multitasking using an event loop). Use `asyncio` for high-concurrency I/O-bound workloads like thousands of network requests, `threading` for blocking I/O with libraries that lack async support, and `multiprocessing` for CPU-bound workloads that need true multi-core parallelism. In practice, they are often combined—for example, an `asyncio` web server offloading CPU-heavy tasks to a `ProcessPoolExecutor`.

**Key Points:**
- **Multithreading (`threading` / `ThreadPoolExecutor`):** Preemptive OS-managed switching; shared memory (needs locks for shared mutable state); ideal for moderate blocking I/O (DB drivers, file I/O, legacy sync SDKs).
- **Multiprocessing (`multiprocessing` / `ProcessPoolExecutor`):** True parallelism across CPU cores with separate memory spaces; higher startup and IPC/serialization (`pickle`) overhead; ideal for CPU-bound tasks (image processing, data crunching).
- **Asyncio (`asyncio`):** Single-threaded, cooperative switching at `await` points; minimal memory footprint per task (scales to 10,000+ concurrent connections); requires non-blocking async libraries (`aiohttp`, `asyncpg`).
- **Rule of Thumb:** CPU-bound → `multiprocessing` (or free-threaded Python); high-concurrency non-blocking I/O → `asyncio`; blocking sync I/O → `threading`.

**Example:**
```python
import asyncio
import time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def cpu_task(n: int) -> int:
    return sum(i * i for i in range(n))

def blocking_io(sec: float) -> str:
    time.sleep(sec)
    return "done"

async def main():
    loop = asyncio.get_running_loop()

    # 1. ThreadPoolExecutor for blocking sync I/O inside asyncio
    with ThreadPoolExecutor() as t_pool:
        io_res = await loop.run_in_executor(t_pool, blocking_io, 0.1)

    # 2. ProcessPoolExecutor for CPU-bound work across cores
    with ProcessPoolExecutor() as p_pool:
        cpu_res = await loop.run_in_executor(p_pool, cpu_task, 1_000_000)

    print(io_res, cpu_res)

if __name__ == "__main__":
    asyncio.run(main())
# Output: done 333332833333500000
```

**Hindi Summary:**
Agar task CPU-heavy hai toh `multiprocessing` use karo kyunki har process ka apna GIL aur memory hoti hai aur true multi-core parallelism milta hai. Agar hazaaron network calls jaise high-concurrency I/O tasks hain aur async libraries available hain toh `asyncio` best hai. Agar sync blocking I/O libraries use karni hain toh `threading` (`ThreadPoolExecutor`) use karo.
