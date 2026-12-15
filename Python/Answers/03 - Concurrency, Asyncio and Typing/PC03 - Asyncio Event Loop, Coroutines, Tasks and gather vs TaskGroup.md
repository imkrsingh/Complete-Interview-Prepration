# PC03. Asyncio Event Loop, Coroutines, Tasks and gather vs TaskGroup

**Interview Answer (Simple):**
In `asyncio`, an event loop is the central scheduler that runs coroutines (`async def` functions) on a single thread, suspending them at `await` points when waiting for I/O and resuming other ready tasks. Calling a coroutine function returns a coroutine object (which does not run until awaited), whereas wrapping it in a `Task` via `asyncio.create_task()` schedules it to run concurrently on the event loop. For running multiple tasks concurrently, `asyncio.gather()` returns a list of results and can optionally swallow exceptions (`return_exceptions=True`), while Python 3.11's `asyncio.TaskGroup` provides structured concurrency—automatically cancelling sibling tasks if any task fails and raising an `ExceptionGroup`.

**Key Points:**
- **Event Loop:** Manages the ready queue and I/O selectors (`epoll`/`kqueue`/`IOCP`); started cleanly via `asyncio.run(main())`.
- **Coroutine vs Task:** A coroutine is a suspendable function (`async def`) that executes only when awaited; a `Task` wraps a coroutine to schedule it immediately for concurrent execution.
- **`asyncio.gather(*aws)`:** Runs awaitables concurrently and returns results in input order; by default, one failure does not automatically cancel sibling tasks, which can leak background work.
- **`asyncio.TaskGroup()` (Python 3.11+):** Context manager enforcing structured concurrency—all tasks finish before exiting the `async with` block, and any unhandled exception cancels remaining tasks and raises an `ExceptionGroup` (handled with `except*`).

**Example:**
```python
import asyncio

async def fetch(name: str, delay: float, fail: bool = False) -> str:
    await asyncio.sleep(delay)
    if fail:
        raise ValueError(f"{name} failed")
    return f"{name} ok"

async def main():
    # 1. gather: returns results in order
    results = await asyncio.gather(fetch("A", 0.1), fetch("B", 0.05))
    print("gather:", results)  # ['A ok', 'B ok']

    # 2. TaskGroup: structured concurrency with automatic cancellation on error
    try:
        async with asyncio.TaskGroup() as tg:
            t1 = tg.create_task(fetch("C", 0.2))
            t2 = tg.create_task(fetch("D", 0.05, fail=True))
    except* ValueError as eg:
        print("TaskGroup caught:", [str(e) for e in eg.exceptions])
        # t1 is automatically cancelled when t2 fails!

asyncio.run(main())
```

**Hindi Summary:**
Event loop ek single-threaded scheduler hai jo coroutines ko `await` par pause aur resume karta hai; `create_task()` coroutine ko concurrently run karne ke liye schedule karta hai. `asyncio.gather()` results list mein deta hai par ek task fail hone par baaki tasks ko automatically cancel nahi karta. Python 3.11+ ka `TaskGroup` structured concurrency deta hai—ek task fail ho toh baaki sab cancel ho jaate hain aur errors `ExceptionGroup` mein milte hain.
