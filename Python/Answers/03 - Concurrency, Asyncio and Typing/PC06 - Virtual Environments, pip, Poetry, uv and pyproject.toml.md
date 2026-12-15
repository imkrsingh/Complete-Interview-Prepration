# PC06. Virtual Environments, pip, Poetry, uv and pyproject.toml

**Interview Answer (Simple):**
A virtual environment (`python -m venv .venv`) isolates a project's Python interpreter and installed packages from the global system Python, preventing version conflicts across projects. `pyproject.toml` (PEP 517/518/621) is now the standard single configuration file for project metadata, dependencies, build backends, and tool settings (like `ruff`, `pytest`, `mypy`). While `pip` is the built-in package installer, modern tools like `Poetry` and `uv` add deterministic lockfiles (`poetry.lock`, `uv.lock`) and environment management—with `uv` (written in Rust) replacing `pip`, `venv`, and `pyenv` at 10–100x faster speeds.

**Key Points:**
- **Virtual Environments:** Isolate `site-packages` per project so Project A can use Django 4 while Project B uses Django 5.
- **`pyproject.toml`:** Replaces scattered `setup.py`, `setup.cfg`, and `MANIFEST.in` with a declarative `[project]` table, `[build-system]`, and `[tool.*]` sections.
- **`pip` vs `Poetry` vs `uv`:** `pip` + `requirements.txt` lacks automatic lockfile resolution; `Poetry` manages venvs, lockfiles, and publishing; `uv` unifies Python version management, venvs, `pip` compatibility, and ultra-fast `uv.lock` resolution.
- **Reproducible Builds:** Always commit lockfiles (`uv.lock` / `poetry.lock`) for applications so dev, CI, and production install exact transitive versions.

**Example:**
```toml
# pyproject.toml
[project]
name = "my-service"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115.0",
    "pydantic>=2.9.0",
]

[project.optional-dependencies]
dev = ["pytest>=8.0", "mypy>=1.11"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.mypy]
strict = true
```
```python
# Common CLI equivalents (run in shell, shown as reference):
# Standard venv + pip:  python -m venv .venv && pip install -e ".[dev]"
# Poetry:               poetry install
# uv (modern/fast):     uv sync   (creates .venv, resolves & installs from uv.lock)
```

**Hindi Summary:**
Virtual environment har project ki dependencies ko isolate rakhta hai taaki version conflicts na hon, aur `pyproject.toml` project metadata, dependencies aur tool configs ka standard single file hai. `pip` basic installer hai, jabki `Poetry` aur `uv` lockfiles aur environment management dete hain—aur `uv` (Rust-based) sabse fast all-in-one tool ban chuka hai.
