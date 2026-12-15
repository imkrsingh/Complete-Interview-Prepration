# FA03. FastAPI Authentication (OAuth2, JWT, RBAC) and Async SQLAlchemy Integration

**Interview Answer (Simple):**
In production FastAPI apps, authentication is typically implemented using **`OAuth2PasswordBearer`** (which extracts the `Authorization: Bearer <token>` header) combined with **JWTs** (`PyJWT`) and **`bcrypt`/`pwdlib`** password hashing. You create a `get_current_user` dependency that decodes the JWT, fetches the user from an **`AsyncSession`** (SQLAlchemy 2.0 + `asyncpg`), and injects the user into protected routes. Role-Based Access Control (**RBAC**) is cleanly layered on top as a reusable dependency factory like `Depends(require_role("admin"))`.

**Key Points:**
- **Password Hashing:** Never store plain passwords; hash with `bcrypt` or `argon2` and verify on `/token` login.
- **JWT Flow:** `/login` verifies credentials and returns a short-lived `access_token` (15–30 min) signed with `HS256`/`RS256`.
- **Reusable Auth + RBAC:** `get_current_user` validates the token; `require_role("admin")` checks `user.role` and raises `403 Forbidden` if unauthorized.
- **Async SQLAlchemy 2.0:** Use `create_async_engine` + `async_sessionmaker` + `async with session:` inside `get_db()` so DB I/O never blocks the event loop.

**Example:**
```python
from datetime import datetime, timedelta, timezone
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
import jwt  # pip install pyjwt

SECRET_KEY = "change-me-in-env"
ALGORITHM = "HS256"
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")
app = FastAPI()

def create_access_token(user_id: str, role: str) -> str:
    payload = {
        "sub": user_id,
        "role": role,
        "exp": datetime.now(timezone.utc) + timedelta(minutes=30),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

async def get_current_user(token: str = Depends(oauth2_scheme)) -> dict:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return {"id": payload["sub"], "role": payload["role"]}
    except jwt.PyJWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
            headers={"WWW-Authenticate": "Bearer"},
        )

def require_role(required_role: str):
    async def checker(user: dict = Depends(get_current_user)) -> dict:
        if user["role"] != required_role:
            raise HTTPException(status_code=403, detail="Insufficient permissions")
        return user
    return checker

@app.get("/me")
async def read_me(user: dict = Depends(get_current_user)):
    return user

@app.delete("/admin/users/{uid}")
async def delete_user(uid: str, admin: dict = Depends(require_role("admin"))):
    return {"deleted": uid, "by": admin["id"]}
```

**Hindi Summary:**
FastAPI mein `OAuth2PasswordBearer` header se Bearer token nikalta hai, `get_current_user` JWT verify karta hai, aur `require_role("admin")` jaise dependency factories RBAC handle karte hain. DB ke liye SQLAlchemy 2.0 `AsyncSession` use karne se event loop block nahi hota.