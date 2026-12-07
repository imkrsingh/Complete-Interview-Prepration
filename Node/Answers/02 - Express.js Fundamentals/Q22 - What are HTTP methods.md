# Q22. What are HTTP methods?

**Interview Answer (Simple):**
HTTP methods—also called HTTP verbs—tell the server what kind of action the client wants to perform on a resource.
The five main methods you use every day in REST APIs map cleanly to CRUD operations: `GET` to read data, `POST` to create new data, `PUT` to replace an entire record, `PATCH` to update part of a record, and `DELETE` to remove it.
Following these standard methods makes APIs predictable and easy for any client to use.

**Key Points:**
- `GET`: reads data without changing anything on the server (should not carry a request body).
- `POST`: creates a new item (for example, adding a new user or order).
- `PUT`: replaces an existing item completely; repeating the same `PUT` gives the same end result.
- `PATCH`: updates only specific fields of an item (like changing just an email address).
- `DELETE`: deletes an item; `OPTIONS` is also used by browsers for CORS permission checks.

**Example:**
```http
GET    /users     -> read users
POST   /users     -> create a user
PUT    /users/5   -> replace user 5 completely
PATCH  /users/5   -> update some fields of user 5
DELETE /users/5   -> delete user 5
```

**Hindi Summary:**
HTTP methods server ko batate hain ki client data ke saath kya action karna chahta hai.
Main 5 methods hain: `GET` (read), `POST` (create), `PUT` (poora replace), `PATCH` (thoda update), aur `DELETE` (remove).
