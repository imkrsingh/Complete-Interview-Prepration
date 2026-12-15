# PP01. FastAPI vs Flask vs Django (When to Choose Which)

**Interview Answer (Simple):**
FastAPI, Flask, and Django are Python's three most popular web frameworks, each built for different project needs. **Django** is a "batteries-included" full-stack framework with a built-in ORM, admin panel, authentication, and migrations, ideal for rapid development of complex, database-driven apps. **Flask** is a lightweight WSGI micro-framework that gives you minimal core features and complete freedom over extensions, great for small services or custom architectures. **FastAPI** is a modern, high-performance ASGI framework built on Starlette and Pydantic that supports `async/await` natively, automatic OpenAPI docs, and type-hint-based validation, making it the top choice for microservices and ML/AI APIs.

**Key Points:**
- **Django (Batteries-Included):** Best for monolithic web apps, CMS, e-commerce, and admin-heavy platforms where built-in ORM, auth, and security save weeks of setup.
- **Flask (Micro-Framework):** Synchronous (WSGI) by default, minimal boilerplate, and flexible—choose it for simple APIs, prototypes, or legacy synchronous stacks.
- **FastAPI (Modern Async API):** Built on ASGI (`uvicorn`), uses Python type hints + Pydantic for fast validation/serialization, and auto-generates Swagger UI (`/docs`) and ReDoc.
- **Performance & Concurrency:** FastAPI excels at high-concurrency I/O-bound workloads (calling external APIs, async DB drivers); Flask and Django (unless using Django's async views) run synchronously per worker.

**Example:**
```python
# Comparing minimal route definitions across all three frameworks

# --- 1. FastAPI (ASGI, async, automatic validation & OpenAPI docs) ---
# from fastapi import FastAPI
# from pydantic import BaseModel
#
# app = FastAPI()
# class Item(BaseModel):
#     name: str
#     price: float
#
# @app.post("/items")
# async def create_item(item: Item):
#     return {"created": item.name, "price": item.price}

# --- 2. Flask (WSGI, minimal micro-framework) ---
# from flask import Flask, request, jsonify
#
# app = Flask(__name__)
# @app.route("/items", methods=["POST"])
# def create_item():
#     data = request.get_json()
#     return jsonify({"created": data["name"], "price": data["price"]})

# --- 3. Django (Batteries-included, explicit request/response + ORM) ---
# from django.http import JsonResponse
# import json
#
# def create_item(request):
#     data = json.loads(request.body)
#     return JsonResponse({"created": data["name"], "price": data["price"]})

# Decision helper runnable in Python:
def recommend_framework(needs_admin: bool, high_async_io: bool, minimal_core: bool) -> str:
    if needs_admin:
        return "Django (built-in ORM, Admin, Auth, Migrations)"
    if high_async_io:
        return "FastAPI (ASGI, async/await, Pydantic validation, auto docs)"
    if minimal_core:
        return "Flask (lightweight WSGI, full flexibility)"
    return "FastAPI or Django depending on team familiarity"

print(recommend_framework(needs_admin=True, high_async_io=False, minimal_core=False))
print(recommend_framework(needs_admin=False, high_async_io=True, minimal_core=False))
# Output:
# Django (built-in ORM, Admin, Auth, Migrations)
# FastAPI (ASGI, async/await, Pydantic validation, auto docs)
```

**Hindi Summary:**
Agar aapko built-in admin panel, ORM, aur auth ke saath jaldi bada monolith app banana hai toh **Django** choose karein. Agar chhota, simple, aur flexible sync service chahiye toh **Flask** best hai. Aur agar high-performance async APIs, microservices, ya AI/ML backend banana hai jisme auto-validation aur Swagger docs milein, toh **FastAPI** sabse best choice hai.
