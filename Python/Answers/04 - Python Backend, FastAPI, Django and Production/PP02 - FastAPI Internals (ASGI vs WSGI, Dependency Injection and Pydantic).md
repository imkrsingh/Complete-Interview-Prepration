# PP02. FastAPI Internals (ASGI vs WSGI, Dependency Injection and Pydantic)

**Interview Answer (Simple):**
FastAPI achieves high speed and developer productivity by combining **Starlette** (for ASGI routing, WebSockets, and middleware) with **Pydantic** (for data validation and serialization using Python type hints). Unlike **WSGI**, which handles one synchronous request per worker thread/process, **ASGI** (Asynchronous Server Gateway Interface) runs on an async event loop (`uvicorn`), allowing a single process to handle thousands of concurrent I/O-bound connections, WebSockets, and HTTP/2. FastAPI's **Dependency Injection** system (`Depends`) lets you declare reusable logic—like DB sessions, auth checks, or pagination—that FastAPI resolves automatically per request, and even cleans up using `yield`.

**Key Points:**
- **WSGI vs ASGI:** WSGI (`gunicorn` + Flask/Django) is synchronous (`callable(environ, start_response)`). ASGI (`uvicorn` + FastAPI) is async (`async def app(scope, receive, send)`), supporting `async/await`, WebSockets, and long-lived connections.
- **Sync vs Async Routes in FastAPI:** `async def` endpoints run directly on the event loop (never block them with `time.sleep` or sync `requests.get`). Regular `def` endpoints are automatically run in an external AnyIO threadpool so they don't block the loop.
- **Pydantic Validation:** Validates incoming JSON, query params, and headers against type annotations at runtime (using Rust-powered `pydantic-core` in v2), returning structured `422 Unprocessable Entity` errors automatically.
- **Dependency Injection (`Depends`):** Supports nested dependencies, per-request caching, and `yield` dependencies for setup/teardown (e.g., closing a DB session after the response).

**Example:**
```python
from typing import Generator
# Conceptual runnable simulation of FastAPI's DI + Pydantic-style validation
from dataclasses import dataclass

@dataclass
class UserCreate:
    username: str
    age: int

    def __post_init__(self):
        if not isinstance(self.username, str) or len(self.username) < 3:
            raise ValueError("username must be at least 3 chars")
        if not isinstance(self.age, int) or self.age < 18:
            raise ValueError("age must be >= 18")

# Simulating a yield dependency (like get_db in FastAPI)
def get_db() -> Generator[dict, None, None]:
    db = {"connected": True, "users": []}
    print("DB session opened")
    try:
        yield db
    finally:
        db["connected"] = False
        print("DB session closed")

def create_user_endpoint(payload: dict):
    # 1. Validation (Pydantic role)
    user = UserCreate(**payload)
    # 2. Dependency resolution (Depends role)
    db_gen = get_db()
    db = next(db_gen)
    try:
        db["users"].append(user.username)
        return {"status": "created", "user": user.username}
    finally:
        # 3. Teardown after response
        next(db_gen, None)

print(create_user_endpoint({"username": "alice", "age": 25}))
# Output:
# DB session opened
# DB session closed
# {'status': 'created', 'user': 'alice'}
```

**Hindi Summary:**
FastAPI **ASGI** par chalta hai (Starlette + Uvicorn), jo WSGI ke mukable ek hi event loop par thousands of concurrent async requests aur WebSockets handle kar sakta hai. **Pydantic** type hints use karke request data ko validate aur serialize karta hai aur galat input par auto `422` error deta hai. **Depends()** se hum DB session ya auth jaise reusable dependencies inject kar sakte hain, aur `yield` use karke request ke baad cleanup bhi automatically kar sakte hain.
