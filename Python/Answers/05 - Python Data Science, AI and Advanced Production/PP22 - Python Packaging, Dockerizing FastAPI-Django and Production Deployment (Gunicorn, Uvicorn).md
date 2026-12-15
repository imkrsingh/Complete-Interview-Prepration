# PP22. Python Packaging, Dockerizing FastAPI-Django and Production Deployment (Gunicorn, Uvicorn)

**Interview Answer (Simple):**
Modern Python packaging uses **`pyproject.toml`** (PEP 517/518/621) with tools like **`uv`**, **`poetry`**, or **`pip`** and lockfiles for reproducible builds. For production containers, you build a **multi-stage Docker image** on a slim base (like `python:3.12-slim`), install dependencies before copying app code for layer caching, and run as a **non-root user**. At runtime, **Django** (WSGI) runs behind **Gunicorn** workers, while **FastAPI** (ASGI) runs on **Uvicorn** (either multiple Uvicorn workers behind Gunicorn's `uvicorn.workers.UvicornWorker`, or `uvicorn --workers N` / Kubernetes pod replicas).

**Key Points:**
- **Modern Packaging (`pyproject.toml`):** Replaces `setup.py`/`setup.cfg` as the single source of truth for project metadata, dependencies, entry points, and build backend (`hatchling`, `setuptools`, `poetry-core`), paired with lockfiles (`uv.lock`, `poetry.lock`) for deterministic builds.
- **Multi-Stage Dockerfiles:** Compile wheels or install dependencies in a `builder` stage, then copy only the virtual environment/packages and app source into a minimal `python:3.12-slim` runtime stage to keep images small and free of build tools (`gcc`).
- **Docker Best Practices:** Copy `pyproject.toml`/lockfile before source code to leverage Docker layer cache, set `PYTHONDONTWRITEBYTECODE=1` and `PYTHONUNBUFFERED=1`, and switch to a non-root `USER`.
- **Gunicorn vs Uvicorn:** **Gunicorn** is a battle-tested pre-fork process manager (WSGI); **Uvicorn** is a fast `asyncio` ASGI server (`uvloop` + `httptools`). Use `gunicorn app.wsgi:application` for sync Django, and `gunicorn -k uvicorn.workers.UvicornWorker main:app` (or single-process `uvicorn` per container in K8s) for FastAPI.
- **Worker Sizing & Health Checks:** A common starting point for CPU-bound/sync Gunicorn workers is `(2 * CPU_cores) + 1`, while async FastAPI needs fewer workers (often 1 per container in Kubernetes with horizontal scaling) plus `/health` readiness/liveness probes and graceful shutdown (`SIGTERM`).

**Example:**
```python
# --- 1. Modern pyproject.toml (PEP 621) ---
# [project]
# name = "orders-api"
# version = "0.1.0"
# requires-python = ">=3.12"
# dependencies = ["fastapi>=0.115", "uvicorn[standard]>=0.32", "gunicorn>=23.0"]

# --- 2. Multi-stage Dockerfile for FastAPI ---
# FROM python:3.12-slim AS builder
# WORKDIR /app
# COPY pyproject.toml requirements.lock ./
# RUN pip install --no-cache-dir --prefix=/install -r requirements.lock
#
# FROM python:3.12-slim AS runtime
# ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
# RUN useradd --create-home appuser
# WORKDIR /app
# COPY --from=builder /install /usr/local
# COPY ./src ./src
# USER appuser
# CMD ["gunicorn", "src.main:app", "-k", "uvicorn.workers.UvicornWorker", "-w", "4", "-b", "0.0.0.0:8000"]

# --- 3. Runnable helper to compute production server command ---
def build_prod_command(framework: str, app_path: str, cpu_cores: int, in_kubernetes: bool = False) -> list[str]:
    if framework.lower() == "django":
        workers = (2 * cpu_cores) + 1
        return ["gunicorn", app_path, "--workers", str(workers), "--bind", "0.0.0.0:8000"]
    if framework.lower() == "fastapi":
        if in_kubernetes:
            # In K8s, scale pods horizontally and keep 1 async worker per container
            return ["uvicorn", app_path, "--host", "0.0.0.0", "--port", "8000"]
        workers = max(2, cpu_cores)
        return ["gunicorn", app_path, "-k", "uvicorn.workers.UvicornWorker", "-w", str(workers), "-b", "0.0.0.0:8000"]
    raise ValueError(f"Unsupported framework: {framework}")

print("Django VM:", " ".join(build_prod_command("django", "core.wsgi:application", cpu_cores=2)))
print("FastAPI VM:", " ".join(build_prod_command("fastapi", "src.main:app", cpu_cores=2)))
print("FastAPI K8s:", " ".join(build_prod_command("fastapi", "src.main:app", cpu_cores=2, in_kubernetes=True)))
# Output:
# Django VM: gunicorn core.wsgi:application --workers 5 --bind 0.0.0.0:8000
# FastAPI VM: gunicorn src.main:app -k uvicorn.workers.UvicornWorker -w 2 -b 0.0.0.0:8000
# FastAPI K8s: uvicorn src.main:app --host 0.0.0.0 --port 8000
```

**Hindi Summary:**
Modern Python packaging mein `pyproject.toml` aur lockfiles (`uv`/`poetry`) use hote hain. Production ke liye **multi-stage `python:3.12-slim` Dockerfile** banate hain jisme dependencies pehle install hoti hain (layer caching ke liye) aur app non-root user se chalta hai. **Django** (WSGI) ko **Gunicorn** ke saath aur **FastAPI** (ASGI) ko **Uvicorn** (VM par `gunicorn -k uvicorn.workers.UvicornWorker`, ya Kubernetes mein single `uvicorn` process + pod scaling) ke saath deploy kiya jata hai.
