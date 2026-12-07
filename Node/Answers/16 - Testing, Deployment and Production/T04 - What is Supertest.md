# T4. What is Supertest?

**Interview Answer (Simple):**
Supertest is a Node.js library used to test HTTP endpoints in Express applications. You pass your Express `app` directly into `request(app)`, send simulated `GET` or `POST` requests with headers and JSON data, and check the status code and response body. The best part is that you do not need to manually start a server on a fixed port — Supertest runs and closes it automatically. For this to work cleanly, we export `app` from `app.js` and keep `app.listen()` in `server.js`.

**Key Points:**
- Tests Express routes, headers, status codes, and JSON responses directly via `request(app)`.
- Uses a temporary port automatically, avoiding port-in-use errors in CI/CD.
- Chains cleanly with `.set()` for headers, `.send()` for body, and `.expect()` for checks.
- Works smoothly inside Jest test suites (`npm test`).
- Separate `app.js` (export `app`) from `server.js` (`app.listen`) so tests exit cleanly.

**Example:**
```js
const request = require('supertest');
const app = require('../app');

test('GET /api/products returns 200', async () => {
  const res = await request(app).get('/api/products').expect(200);
  expect(Array.isArray(res.body.data)).toBe(true);
});
```

**Hindi Summary:**
Supertest Express APIs ko test karne ki library hai jisme hum `request(app)` ko apna Express app pass karte hain.
Ye bina server ko manually port par start kiye HTTP requests bhejta hai aur status code, headers aur JSON body check karta hai.
Iske liye `app.js` ko `server.js` (`app.listen`) se alag rakhna zaroori hota hai.
