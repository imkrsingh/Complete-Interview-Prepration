# PP08. Python Coding Problems (Two Sum, LRU Cache, Rate Limiter, Flatten)

**Interview Answer (Simple):**
Backend Python interviews frequently pair core DSA problems with practical system-building tasks. **Two Sum** uses a hash map (`dict`) for $O(n)$ lookup of complements. **LRU Cache** combines a doubly linked list and a hash map (or Python's `collections.OrderedDict`) to achieve $O(1)$ `get` and `put` with least-recently-used eviction. A **Sliding Window Rate Limiter** tracks request timestamps per user using a `collections.deque` to enforce $N$ requests per $T$ seconds in $O(1)$ amortized time. **Flatten Nested List/Dict** uses recursion or an explicit stack to normalize arbitrarily nested structures cleanly.

**Key Points:**
- **Two Sum:** Single-pass `seen = {}` mapping `num -> index`; check `target - num in seen` before inserting. Time: $O(n)$, Space: $O(n)$.
- **LRU Cache:** `OrderedDict.move_to_end(key)` marks recent use; `popitem(last=False)` evicts the oldest entry when capacity is exceeded. Time: $O(1)$ per operation.
- **Sliding Window Rate Limiter:** For each `user_id`, pop timestamps older than `now - window` from the left of a `deque`; if `len(q) < limit`, append `now` and allow.
- **Flatten Nested Structure:** Handle `list`/`tuple` recursively (or with `yield from`) without mutating inputs.

**Example:**
```python
from collections import OrderedDict, defaultdict, deque

# 1. Two Sum - O(n) time, O(n) space
def two_sum(nums: list[int], target: int) -> list[int]:
    seen: dict[int, int] = {}
    for i, num in enumerate(nums):
        comp = target - num
        if comp in seen:
            return [seen[comp], i]
        seen[num] = i
    return []

# 2. LRU Cache - O(1) get and put using OrderedDict
class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache: OrderedDict[int, int] = OrderedDict()

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.cap:
            self.cache.popitem(last=False)

# 3. Sliding Window Rate Limiter
class RateLimiter:
    def __init__(self, max_requests: int, window_sec: float):
        self.max_requests = max_requests
        self.window_sec = window_sec
        self.requests: dict[str, deque[float]] = defaultdict(deque)

    def allow(self, user_id: str, now: float) -> bool:
        q = self.requests[user_id]
        while q and q[0] <= now - self.window_sec:
            q.popleft()
        if len(q) < self.max_requests:
            q.append(now)
            return True
        return False

# 4. Flatten arbitrarily nested list
def flatten(items: list) -> list:
    result = []
    for item in items:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)
    return result

# Quick verification
print("Two Sum:", two_sum([2, 7, 11, 15], 9))  # [0, 1]

lru = LRUCache(2)
lru.put(1, 10)
lru.put(2, 20)
_ = lru.get(1)   # 1 becomes most recently used
lru.put(3, 30)   # evicts key 2
print("LRU get(2), get(1):", lru.get(2), lru.get(1))  # -1, 10

rl = RateLimiter(max_requests=2, window_sec=10.0)
print("RateLimiter:", rl.allow("u1", 1.0), rl.allow("u1", 5.0), rl.allow("u1", 8.0), rl.allow("u1", 12.0))
# True, True, False, True

print("Flatten:", flatten([1, [2, [3, 4], 5], 6]))  # [1, 2, 3, 4, 5, 6]
```

**Hindi Summary:**
Python backend interviews mein yeh 4 problems bahut common hain: **Two Sum** (`dict` se $O(n)$ complement lookup), **LRU Cache** (`OrderedDict` ke `move_to_end` aur `popitem(last=False)` se $O(1)$ get/put), **Sliding Window Rate Limiter** (`deque` se purane timestamps pop karke limit check), aur **Flatten** (recursion ya generator `yield from` se nested list ko flat banana).
