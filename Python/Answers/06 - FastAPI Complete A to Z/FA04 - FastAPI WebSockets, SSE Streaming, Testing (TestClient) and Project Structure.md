# FA04. FastAPI WebSockets, SSE Streaming, Testing (TestClient) and Project Structure

**Interview Answer (Simple):**
Because FastAPI runs on ASGI, it natively supports **WebSockets** (`@app.websocket("/ws")`) for bidirectional real-time chat/notifications and **Server-Sent Events (`StreamingResponse`)** for one-way LLM/log streaming. For testing, FastAPI provides **`TestClient`** (sync, built on `httpx`) and supports **`httpx.AsyncClient`** with `ASGITransport` for async tests, plus **`app.dependency_overrides`** to swap real DBs/APIs with mocks. In production, organize FastAPI by domain/layer (`app/routers`, `app/schemas`, `app/models`, `app/services`, `app/core/config.py` using `pydantic-settings`).

**Key Points:**
- **WebSockets:** Accept with `await ws.accept()`, loop with `await ws.receive_text()`, and catch `WebSocketDisconnect` to remove closed clients from a `ConnectionManager`.
- **Testing with `dependency_overrides`:** Override `app.dependency_overrides[get_db] = override_get_db` in `pytest` fixtures so tests hit an isolated test DB or in-memory fake.
- **Config Management:** Use `pydantic_settings.BaseSettings` to load and validate `.env` variables at startup (fail fast if `DATABASE_URL` or `SECRET_KEY` is missing).
- **Clean Architecture:** Keep routers thin (HTTP/validation only) and put business logic in `services/` so it's reusable in Celery workers and easy to unit-test.

**Example:**
```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect, Depends
from fastapi.testclient import TestClient

app = FastAPI()

# 1. WebSocket Endpoint
@app.websocket("/ws/{client_id}")
async def websocket_endpoint(websocket: WebSocket, client_id: str):
    await websocket.accept()
    try:
        while True:
            msg = await websocket.receive_text()
            await websocket.send_text(f"{client_id}: {msg}")
    except WebSocketDisconnect:
        print(f"Client {client_id} disconnected")

# 2. Dependency Override in pytest
def get_settings():
    return {"env": "prod"}

@app.get("/info")
def info(settings: dict = Depends(get_settings)):
    return settings

def test_info_override():
    app.dependency_overrides[get_settings] = lambda: {"env": "test"}
    client = TestClient(app)
    res = client.get("/info")
    assert res.status_code == 200
    assert res.json() == {"env": "test"}
    app.dependency_overrides.clear()
```

**Hindi Summary:**
ASGI ki wajah se FastAPI mein `@app.websocket` se real-time chat aur `StreamingResponse` se SSE streaming easily banti hai. Testing ke liye `TestClient` + `app.dependency_overrides` se real DB ko mock se replace kar sakte hain, aur production mein routers ko thin rakh kar logic `services/` mein rakhte hain.