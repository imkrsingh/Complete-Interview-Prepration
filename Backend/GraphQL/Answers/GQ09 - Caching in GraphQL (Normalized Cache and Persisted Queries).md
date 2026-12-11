# GQ09. Caching in GraphQL (Normalized Cache & Persisted Queries)

**Interview Answer (Simple):**
Because GraphQL sends `POST /graphql` requests, standard **HTTP GET / CDN caching doesn't work out of the box**. GraphQL solves caching via:
1. **Client-Side Normalized Cache (Apollo Client / Relay / Urql):** Stores each entity by `__typename + id` (`User:101`) in a flat graph so updating a user in one query automatically updates it everywhere in the UI.
2. **Automatic Persisted Queries (APQ):** Client sends a short SHA-256 **query hash** via `GET` instead of the full query string, enabling CDN/browser caching and smaller payloads.
3. **Server-Side / Redis Caching:** Cache expensive resolver results in Redis or use `@cacheControl` directives.

**Example:**
```text
Apollo Normalized Cache:
User:101 -> { id: "101", name: "Aman" }
Post:55  -> { id: "55", title: "GraphQL", author: Ref("User:101") }
```

**Hindi Summary:**
`POST /graphql` par normal HTTP caching nahi chalti, isliye GraphQL mein **Normalized Client Cache** (`__typename + id`, jaise Apollo Client), **Persisted Queries (APQ)** (`GET` + query hash CDN ke liye), aur server par **Redis caching** use hoti hai.
