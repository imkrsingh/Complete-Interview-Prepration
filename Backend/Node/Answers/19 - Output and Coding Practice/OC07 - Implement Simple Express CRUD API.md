# OC7. Implement Simple Express CRUD API

**Interview Answer (Simple):**
Create an Express app with `express.json()` middleware, an in-memory array as a store, and RESTful routes for `GET`, `POST`, `PUT`/`PATCH`, and `DELETE`. Always return proper HTTP status codes (`200`, `201`, `404`, `400`).

**Key Points:**
- `app.use(express.json())` is required to parse `req.body`.
- Return `201` on creation, `404` when an item ID is not found, `204` or `200` on delete.
- Convert `req.params.id` (always a string) before comparing with numeric IDs.

**Example:**
```js
const express = require("express");
const app = express();
app.use(express.json());
let items = [{ id: 1, name: "Book" }];

app.get("/items", (req, res) => res.json(items));
app.post("/items", (req, res) => {
  const item = { id: Date.now(), name: req.body.name };
  items.push(item);
  res.status(201).json(item);
});
app.delete("/items/:id", (req, res) => {
  items = items.filter((i) => i.id !== Number(req.params.id));
  res.status(204).send();
});
app.listen(3000);
```

**Hindi Summary:**
Express mein CRUD API banane ke liye `express.json()` middleware lagakar `GET`, `POST`, `PUT`, aur `DELETE` routes define karte hain. Har response mein sahi status code (`201`, `404`, `204`) bhejna aur `req.params.id` ko number mein convert karna dhyan rakhein.
