# GQ01. What is GraphQL and REST vs GraphQL

**Interview Answer (Simple):**
**GraphQL** is a query language and runtime for APIs (created by Meta) that lets clients request **exact fields** they need from a single `/graphql` endpoint.
- **Solves Over-fetching:** In REST, `GET /users/1` returns all 20 fields even if the UI only needs `name` and `avatar`. GraphQL returns only `{ name, avatar }`.
- **Solves Under-fetching:** In REST, loading a user + their posts + followers may require 3 separate requests. GraphQL fetches nested data in **1 request**.
- **REST vs GraphQL:** REST uses multiple endpoints + HTTP verbs/status codes + built-in HTTP caching; GraphQL uses a single `POST /graphql` endpoint with a strongly typed schema.

**Example:**
```graphql
query {
  user(id: "101") {
    name
    posts(limit: 3) {
      title
    }
  }
}
```

**Hindi Summary:**
**GraphQL** ek API query language hai jisme client single `/graphql` endpoint se sirf wahi exact fields maang sakta hai jo UI ko chahiye. Isse **over-fetching** (extra data aana) aur **under-fetching** (multiple API calls lagna) dono problems solve hoti hain.
