# PP10. HTTP APIs (requests, httpx) and Web Scraping (BeautifulSoup)

**Interview Answer (Simple):**
In Python, **`requests`** is the classic synchronous library for making HTTP API calls (`GET`, `POST`, headers, JSON, sessions), while **`httpx`** is its modern successor that supports both synchronous and asynchronous (`async/await`) requests along with HTTP/2 and connection pooling. For web scraping static HTML pages, **`BeautifulSoup`** (`bs4`) parses raw HTML/XML into a navigable tree so you can extract tags, attributes, and text using methods like `find()`, `find_all()`, or CSS selectors (`select()`). In production, always set explicit timeouts, reuse sessions/clients for connection pooling, handle HTTP status codes (`raise_for_status()`), and respect `robots.txt` and rate limits when scraping.

**Key Points:**
- **`requests` vs `httpx`:** `requests` is sync-only and great for scripts; `httpx` has a nearly identical API, adds `AsyncClient` for FastAPI/asyncio services, and supports HTTP/2.
- **Sessions & Connection Pooling:** Using `requests.Session()` or `httpx.Client()` / `httpx.AsyncClient()` reuses TCP/TLS connections across requests, dramatically improving throughput.
- **Reliability Best Practices:** Always pass `timeout=...`, call `response.raise_for_status()`, and add retries with exponential backoff for transient `429`/`5xx` errors.
- **Web Scraping with BeautifulSoup:** Pair an HTTP client (or local HTML) with `BeautifulSoup(html, "html.parser")` (or `"lxml"` for speed) and use `.select("css.selector")` or `.find_all(...)` to extract structured data; for JS-rendered SPAs, use Playwright/Selenium instead.

**Example:**
```python
# 1. HTTP APIs with requests & httpx (structure + runnable parsing demo)

# --- Synchronous API call with Session + timeout ---
# import requests
# with requests.Session() as session:
#     session.headers.update({"Authorization": "Bearer <token>"})
#     resp = session.get("https://api.example.com/users", params={"page": 1}, timeout=5)
#     resp.raise_for_status()
#     data = resp.json()

# --- Async API call with httpx.AsyncClient ---
# import httpx
# async def fetch_user(user_id: int) -> dict:
#     async with httpx.AsyncClient(timeout=5.0, http2=True) as client:
#         resp = await client.get(f"https://api.example.com/users/{user_id}")
#         resp.raise_for_status()
#         return resp.json()

# 2. Runnable HTML parsing demo (mirrors BeautifulSoup's select/find workflow)
from html.parser import HTMLParser

sample_html = """
<html>
  <body>
    <div class="product"><h2>Laptop</h2><span class="price">$999</span></div>
    <div class="product"><h2>Mouse</h2><span class="price">$25</span></div>
  </body>
</html>
"""

# With BeautifulSoup (pip install beautifulsoup4):
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(sample_html, "html.parser")
# items = [
#     {"name": card.select_one("h2").text, "price": card.select_one(".price").text}
#     for card in soup.select("div.product")
# ]

# Built-in fallback demonstration:
class SimpleProductParser(HTMLParser):
    def __init__(self):
        super().__init__()
        self._capture = None
        self.products = []
        self._current = {}

    def handle_starttag(self, tag, attrs):
        attr_dict = dict(attrs)
        if tag == "h2":
            self._capture = "name"
        elif tag == "span" and attr_dict.get("class") == "price":
            self._capture = "price"

    def handle_data(self, data):
        if self._capture and data.strip():
            self._current[self._capture] = data.strip()
            if len(self._current) == 2:
                self.products.append(self._current)
                self._current = {}
            self._capture = None

parser = SimpleProductParser()
parser.feed(sample_html)
print(parser.products)
# Output:
# [{'name': 'Laptop', 'price': '$999'}, {'name': 'Mouse', 'price': '$25'}]
```

**Hindi Summary:**
Python mein synchronous HTTP API calls ke liye **`requests`** aur modern sync + async (`async/await`, HTTP/2) calls ke liye **`httpx`** use hota hai. Production mein hamesha `Session`/`AsyncClient` (connection reuse), `timeout`, aur `raise_for_status()` use karna chahiye. Static HTML pages se data nikalne (web scraping) ke liye **`BeautifulSoup`** use karke tags aur CSS selectors (`select`, `find_all`) se structured data extract kiya jaata hai.
