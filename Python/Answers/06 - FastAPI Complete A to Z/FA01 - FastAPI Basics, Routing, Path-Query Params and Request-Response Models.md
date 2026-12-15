# FA01. FastAPI Basics, Routing, Path-Query Params and Request-Response Models

**Interview Answer (Simple):**
**FastAPI** is a modern, high-performance Python web framework built on **Starlette** (ASGI) and **Pydantic** (validation). You define routes with `@app.get()`, `@app.post()`, etc., organize large apps with **`APIRouter`**, and declare **Path** (`/users/{id}`), **Query** (`?limit=10`), and **Request Body** (`BaseModel`) parameters using standard Python type hints. FastAPI automatically validates incoming data, returns `422 Unprocessable Entity` on invalid payloads, filters outgoing data via **`response_model`**, and generates interactive **Swagger (`/docs`)** and **ReDoc (`/redoc`)** documentation out of the box.

**Key Points:**
- **APIRouter:** Split endpoints into modular files (`users.py`, `orders.py`) and mount them with `app.include_router(router, prefix="/api/v1", tags=["Users"])`.
- **Pydantic v2 Validation:** Use `Field(min_length=3, gt=0)` and `@field_validator` for strict input rules.
- **`response_model` Security:** Always set `response_model=UserOut` so sensitive DB fields (like `hashed_password`) are stripped from the JSON response.
- **File Uploads & Status Codes:** Use `status.HTTP_201_CREATED` for POST creations, and `UploadFile = File(...)` (which streams large files cleanly instead of loading everything into RAM).

**Example:**
```python
from fastapi import FastAPI, APIRouter, Path, Query, UploadFile, File, status
from pydantic import BaseModel, Field

app = FastAPI(title="Store API")
router = APIRouter(prefix="/items", tags=["Items"])

class ItemIn(BaseModel):
    name: str = Field(min_length=2, max_length=50)
    price: float = Field(gt=0)
    secret_cost: float = 0.0

class ItemOut(BaseModel):
    id: int
    name: str
    price: float

@router.post("/", response_model=ItemOut, status_code=status.HTTP_201_CREATED)
async def create_item(item: ItemIn):
    # secret_cost is automatically stripped because response_model=ItemOut
    return {"id": 1, **item.model_dump()}

@router.get("/{item_id}")
async def get_item(
    item_id: int = Path(gt=0),
    q: str | None = Query(default=None, max_length=20),
):
    return {"item_id": item_id, "q": q}

@router.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    return {"filename": file.filename, "content_type": file.content_type}

app.include_router(router)
# Run: uvicorn main:app --reload
```

**Hindi Summary:**
FastAPI mein Python type hints se hi Path, Query, aur Body (`BaseModel`) validation automatic ho jaati hai aur Swagger `/docs` free mein milta hai. Large apps ko `APIRouter` se modular banate hain, aur `response_model` lagane se sensitive fields (jaise password) response se automatic hat jaate hain.