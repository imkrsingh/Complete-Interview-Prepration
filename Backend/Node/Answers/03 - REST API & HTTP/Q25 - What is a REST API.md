# Q25. What is a REST API?

**Interview Answer (Simple):**
A REST API is a standard way for a frontend and backend to talk over HTTP using clean URLs and HTTP methods. Each URL points to a resource like users or orders, and the method says what to do—GET to read, POST to create, PUT or PATCH to update, and DELETE to remove. It is stateless, which means the server does not remember past requests, so every request sends everything needed, like your login token.

**Key Points:**
- **Nouns in URLs:** Use `/api/v1/users` instead of `/getUsers`, and add query params for filters (`?page=2`).
- **Standard HTTP methods:** `GET` (read), `POST` (create), `PUT`/`PATCH` (update), `DELETE` (delete).
- **Stateless:** The server stores no session memory between requests; each call stands alone.
- **Consistent JSON & codes:** Return clean JSON along with status codes like `200`, `201`, or `404`.

**Example:**
```text
GET    /api/v1/users      -> list all users
POST   /api/v1/users      -> create a new user
PATCH  /api/v1/users/5    -> update part of user 5
DELETE /api/v1/users/5    -> delete user 5
```

**Hindi Summary:**
REST API frontend aur backend ke beech HTTP par baat karne ka ek simple tareeka hai.
Har URL ek resource hota hai (jaise `/users`) aur HTTP method action batata hai (GET, POST, PUT/PATCH, DELETE).
Har request stateless hoti hai, matlab server purani request yaad nahi rakhta aur har baar token saath aata hai.
