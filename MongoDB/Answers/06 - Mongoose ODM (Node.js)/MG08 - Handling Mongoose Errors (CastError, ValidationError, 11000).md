# MG8. Handling Mongoose Errors (CastError, ValidationError, 11000)

**Interview Answer (Simple):**
In Express/Node.js apps, three Mongoose errors happen most often and should be mapped to clean HTTP status codes. A **CastError** happens when an invalid ID format (like a bad `ObjectId`) is passed, and should return `400 Bad Request`. A **ValidationError** happens when required fields or schema rules fail, also returning `400`. Error code **11000** is a MongoDB duplicate key error on a `unique` index, which should return `409 Conflict`.

**Key Points:**
- `err.name === "CastError"`: Invalid `ObjectId` or wrong type in query -> return `400`.
- `err.name === "ValidationError"`: Schema rules failed; extract messages from `Object.values(err.errors)` -> `400`.
- `err.code === 11000`: Duplicate value on a unique index (e.g., email already exists) -> `409`.
- Handle all three in one central Express error-handling middleware.

**Example:**
```js
if (err.name === "CastError") return res.status(400).json({ error: "Invalid ID" });
if (err.name === "ValidationError") return res.status(400).json({ error: err.message });
if (err.code === 11000) return res.status(409).json({ error: "Duplicate field value" });
```

**Hindi Summary:**
`CastError` tab aata hai jab galat `ObjectId` ya galat type pass ho, ispar `400` return karte hain.
`ValidationError` schema rules fail hone par aata hai (`400`), aur `11000` unique field duplicate hone par (`409 Conflict`).
In teeno ko central Express error middleware mein handle karna best practice hai.
