# PP05. Testing in Python (pytest, Fixtures, Mocking and Parametrize)

**Interview Answer (Simple):**
`pytest` is the industry-standard Python testing framework because it uses plain `assert` statements, provides detailed failure introspection, and scales cleanly from unit tests to integration tests. **Fixtures** (`@pytest.fixture`) handle reusable setup and teardown (such as creating a test database or API client) via dependency injection and `yield`. **`@pytest.mark.parametrize`** lets you run the same test function across multiple input/output combinations without duplicating code. **Mocking** (`unittest.mock.patch`, `MagicMock`, or `pytest-mock`'s `mocker`) replaces external dependencies like payment gateways, HTTP APIs, or clocks so tests stay fast, deterministic, and isolated.

**Key Points:**
- **Fixtures & Scopes:** Fixtures support `scope="function"` (default), `"class"`, `"module"`, and `"session"`. Using `yield` inside a fixture runs teardown code even if the test fails. `conftest.py` shares fixtures across test files automatically.
- **Parametrize:** Eliminates repetitive test functions and clearly reports which parameter case failed.
- **Mocking (`patch` vs `monkeypatch`):** Always patch **where the object is looked up/imported**, not where it is defined (e.g., `@patch("app.service.requests.get")`). Use `autospec=True` to catch signature mismatches.
- **FastAPI/API Testing:** Use `TestClient(app)` (sync) or `httpx.AsyncClient` (async) along with `app.dependency_overrides` to swap real DB/auth dependencies for test doubles.

**Example:**
```python
# Runnable example demonstrating pytest-style fixture, parametrize, and mocking concepts
from unittest.mock import MagicMock, patch

# Code under test
def fetch_discount(user_id: int, api_client) -> float:
    data = api_client.get_user(user_id)
    return 0.20 if data.get("tier") == "gold" else 0.05

# 1. Mocking external dependency
mock_client = MagicMock()
mock_client.get_user.side_effect = lambda uid: {"tier": "gold"} if uid == 1 else {"tier": "free"}

# 2. Parametrized test cases
test_cases = [
    (1, 0.20),
    (2, 0.05),
]

for user_id, expected in test_cases:
    result = fetch_discount(user_id, mock_client)
    assert result == expected, f"Expected {expected}, got {result}"

assert mock_client.get_user.call_count == 2
print("All parametrized & mocked assertions passed!")

# In real pytest:
# @pytest.mark.parametrize("user_id,expected", [(1, 0.20), (2, 0.05)])
# def test_fetch_discount(user_id, expected, mocker):
#     client = mocker.MagicMock()
#     client.get_user.return_value = {"tier": "gold" if user_id == 1 else "free"}
#     assert fetch_discount(user_id, client) == expected
```

**Hindi Summary:**
`pytest` Python mein testing ke liye standard hai kyunki isme simple `assert` use hota hai aur **fixtures** (`@pytest.fixture` + `yield`) se setup/teardown clean rehta hai. **`@pytest.mark.parametrize`** se ek hi test function ko multiple inputs par chala sakte hain, aur **Mocking** (`unittest.mock.patch` / `mocker`) se external APIs ya DB ko fake karke fast aur reliable unit tests likh sakte hain.
