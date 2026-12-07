# Q18. What is the difference between req.params and req.query?

**Interview Answer (Simple):**
Both `req.params` and `req.query` let you read values sent in the URL, just from different parts of it.
`req.params` reads dynamic values inside the URL path itself, like getting `42` from `/users/42` when your route is `/users/:id`.
`req.query` reads the optional `key=value` pairs after the question mark `?`, like `role=admin` in `/users/42?role=admin`.

**Key Points:**
- `req.params` comes from route placeholders (`:id`) and usually identifies which specific item you want.
- `req.query` comes after `?` in the URL and is mostly used for search, filters, sorting, and pagination.
- Values in both arrive as strings, so convert numbers with `Number(...)` before doing math.
- Missing a route param changes the URL path, while query parameters are optional.

**Example:**
```js
// Request URL: GET /users/42?role=admin
app.get('/users/:id', (req, res) => {
  res.json({ id: req.params.id, role: req.query.role }); // { id: '42', role: 'admin' }
});
```

**Hindi Summary:**
`req.params` URL path ke andar wale dynamic part (`/users/:id` se `42`) ko padhta hai, jo kisi specific item ko identify karta hai.
`req.query` `?` ke baad wale key-value pairs (`?role=admin`) ko padhta hai, jo filtering, search aur pagination ke liye use hota hai.
