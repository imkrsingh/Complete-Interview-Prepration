# FA02. FastAPI Dependency Injection, Lifespan, Middleware, CORS and Error Handling

**Interview Answer (Simple):**
FastAPI's **`Depends()`** system provides clean, composable Dependency Injection for sharing DB sessions, auth checks, pagination, and rate limiting across routes. Using **`yield`** inside a dependency guarantees cleanup (like closing a DB session) after the response is sent. For app-wide startup and shutdown (initializing DB pools, Redis clients, or ML models), modern FastAPI uses the **`lifespan`** async context manager instead of deprecated `@app.on_event`. Cross-cutting concerns like CORS, request timing, and uniform JSON error responses are handled via **Middleware** and **`@app.exception_handler`**.

**Key Points:**
- **Dependency Injection (`Depends`):** Supports nested dependencies and per-request caching (if two dependencies ask for the same `get_db`, FastAPI runs it once per request).
- **Lifespan Events:** `@asynccontextmanager async def lifespan(app: FastAPI):` runs setup before `yield` and cleanup after `yield`.
- **Middleware & CORS:** Add `CORSMiddleware` for frontend origins (`allow_origins=[...]`), and `@app.middleware("http")` for logging/timing/request IDs.
- **Custom Exception Handlers:** Raise `HTTPException(status_code=404, detail=...)` or custom domain exceptions mapped to clean JSON via `@app.exception_handler(MyError)`.

**Example:**
```python
from contextlib import asynccontextmanager
import time
from fastapi import FastAPI, Depends, HTTPException, Request
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse

@asynccontextmanager
async def lifespan(app: FastAPI):
    print("Startup: connecting DB & Redis pools...")
    yield
    print("Shutdown: closing pools cleanly...")

app = FastAPI(lifespan=lifespan)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.middleware("http")
async def add_timing_header(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)
    response.headers["X-Process-Time"] = f"{time.perf_counter() - start:.4f}s"
    return response

class ItemNotFound(Exception):
    def __init__(self, item_id: int):
        self.item_id = item_id

@app.exception_handler(ItemNotFound)
async def item_not_found_handler(request: Request, exc: ItemNotFound):
    return JSONResponse(status_code=404, content={"error": f"Item {exc.item_id} not found"})

def get_db():
    db = {"connected": True}
    try:
        yield db
    finally:
        db["connected"] = False  # Always runs after request finishes

@app.get("/check/{item_id}")
async def check_item(item_id: int, db=Depends(get_db)):
    if item_id == 0:
        raise ItemNotFound(item_id)
    return {"db_active": db["connected"], "item_id": item_id}
```

**Hindi Summary:**
FastAPI mein `Depends()` aur `yield` se DB sessions aur auth cleanly inject aur auto-close hote hain. App startup/shutdown ke liye `lifespan` use hota hai, CORS/logging ke liye Middleware, aur clean JSON errors ke liye `HTTPException` / `@app.exception_handler`.