# ⚡ GraphQL — Complete Cheat Sheet (12 Q&As)

> Every single question from **GraphQL** with its concise interview answer, Hindi recall, and direct link to the full file.

## General

### 1. [GQ01. What is GraphQL and REST vs GraphQL](../Backend/GraphQL/Answers/GQ01%20-%20What%20is%20GraphQL%20and%20REST%20vs%20GraphQL.md)
**GraphQL** is a query language and runtime for APIs (created by Meta) that lets clients request **exact fields** they need from a single `/graphql` endpoint.
- **Solves Over-fetching:** In REST, `GET /users/1` returns all 20 fields even if the UI only needs `name` and `avatar`. GraphQL returns only `{ name, avatar }`.
- **Solves Under-fetching:** In REST, loading a user + their posts + followers may require 3 separate requests. GraphQL fetches nested data in **1 request**.
- **REST vs GraphQL:** REST uses multiple endpoints + HTTP verbs/status codes + built-in HTTP caching; GraphQL uses a single `POST /graphql` endpoint with a strongly typed schema.

**Hindi Recall:** **GraphQL** ek API query language hai jisme client single `/graphql` endpoint se sirf wahi exact fields maang sakta hai jo UI ko chahiye. Isse **over-fetching** (extra data aana) aur **under-fetching** (multiple API calls lagna) dono problems solve hoti hain.

### 2. [GQ02. GraphQL Schema, SDL, Scalar Types & Non-Null (`!`)](../Backend/GraphQL/Answers/GQ02%20-%20GraphQL%20Schema%2C%20SDL%2C%20Types%20and%20Non-Null.md)
The **GraphQL Schema** is a strongly typed contract between client and server, written using **SDL (Schema Definition Language)**:
- **Built-in Scalar Types:** `Int`, `Float`, `String`, `Boolean`, `ID` (unique identifier).
- **Object Types:** Custom entities like `type User { id: ID!, name: String! }`.
- **Non-Null (`!`):** Guarantees the field cannot return `null` (`name: String!` is required; `[String!]!` means a non-null list of non-null strings).
- **Root Types:** `Query` (reads), `Mutation` (writes), and `Subscription` (real-time).

**Hindi Recall:** **GraphQL Schema (SDL)** client aur server ke beech ek strict type contract hota hai. Isme built-in scalars (`Int`, `Float`, `String`, `Boolean`, `ID`), custom object types, aur **`!`** (non-null guarantee) use hota hai.

### 3. [GQ03. Queries, Mutations & Subscriptions in GraphQL](../Backend/GraphQL/Answers/GQ03%20-%20Queries%2C%20Mutations%20and%20Subscriptions.md)
1. **Query:** Fetches data (equivalent to REST `GET`). Multiple queries in one request run in **parallel**.
2. **Mutation:** Modifies data — create, update, or delete (equivalent to `POST`/`PUT`/`DELETE`). Multiple mutations in one request run **sequentially** to avoid race conditions.
3. **Subscription:** Maintains a persistent **WebSocket** connection so the server pushes real-time events to clients (e.g., live chat, notifications, order status).

**Hindi Recall:** **Query** data padhne ke liye (parallel run hoti hain), **Mutation** data create/update/delete karne ke liye (sequential run hoti hain), aur **Subscription** WebSockets ke through real-time updates push karne ke liye use hoti hai.

### 4. [GQ04. Resolvers, Context, Arguments & Parent Object](../Backend/GraphQL/Answers/GQ04%20-%20Resolvers%2C%20Context%2C%20Arguments%20and%20Parent.md)
A **Resolver** is a function that actually fetches/computes the data for a single field in the schema. Every resolver receives **4 parameters**: `(parent, args, context, info)`:
1. **`parent` (or `root`):** Result returned by the parent field's resolver (used in nested fields like `User.posts`).
2. **`args`:** Arguments passed in the query (`user(id: "1")` -> `args.id`).
3. **`context`:** Shared per-request object (holds authenticated `user`, DB connection, DataLoaders).
4. **`info`:** AST/execution metadata about the query (selected fields, schema info).

**Hindi Recall:** **Resolver** ek function hai jo schema ki field ke liye actual data laata hai. Isme 4 arguments milte hain: **`parent`** (outer field ka result), **`args`** (query inputs), **`context`** (per-request auth user/DB/DataLoader), aur **`info`** (query metadata).

### 5. [GQ05. The N+1 Query Problem in GraphQL & How DataLoader Solves It](../Backend/GraphQL/Answers/GQ05%20-%20N%2B1%20Query%20Problem%20and%20DataLoader.md)
- **N+1 Problem:** When fetching `N` users (`1` query: `SELECT * FROM users`) and each user's `posts` resolver runs a separate query (`SELECT * FROM posts WHERE user_id = ?`), it triggers `1 + N` database queries!
- **Solution — DataLoader:** Created per request in `context`, **DataLoader** solves N+1 in two ways:
  1. **Batching:** Collects all individual `.load(userId)` calls within a single event loop tick and executes **one** batched query (`WHERE user_id IN (1, 2, 3...)`).
  2. **Per-Request Caching:** Deduplicates repeated `.load(id)` calls for the same ID within the same request.

**Hindi Recall:** GraphQL mein **N+1 problem** tab aati hai jab `N` parent items ke liye nested resolver `N` alag DB queries chala deta hai (`1 + N` queries). **DataLoader** ek hi tick ki saari IDs ko **batch** karke single `IN (...)` query chalata hai aur per-request caching karta hai.

### 6. [GQ06. Input Types, Interfaces, Unions & Enums in GraphQL](../Backend/GraphQL/Answers/GQ06%20-%20Input%20Types%2C%20Interfaces%2C%20Unions%20and%20Enums.md)
- **`input` Type:** Special object type used only as **arguments** in Queries/Mutations (`input CreateUserInput { name: String! }`). Regular `type` cannot be used as an input.
- **`enum`:** Restricts a field to a fixed set of allowed values (`enum Role { ADMIN USER }`).
- **`interface`:** Abstract type defining shared fields that multiple object types must implement (requires `__resolveType`).
- **`union`:** Represents one of several distinct object types that don't share common fields (`union SearchResult = User | Post`), queried using inline fragments (`... on User`).

**Hindi Recall:** Mutation arguments ke liye **`input`** type use hota hai, fixed options ke liye **`enum`**, shared fields ke liye **`interface`**, aur alag-alag return types (jaise `User | Post`) ke liye **`union`** + inline fragments (`... on User`) use hote hain.

### 7. [GQ07. Pagination in GraphQL (Offset vs Cursor-Based / Relay Connections)](../Backend/GraphQL/Answers/GQ07%20-%20Pagination%20in%20GraphQL%20(Offset%20vs%20Cursor-Based).md)
1. **Offset-Based (`limit`, `offset`):** Simple for page numbers, but suffers from duplicate/skipped items if new records are inserted while scrolling, and slows down at deep offsets.
2. **Cursor-Based (Relay Connection Spec — Recommended):** Uses an opaque cursor (`after`, `first`) pointing to a specific item, returning `edges` (`node` + `cursor`) and `pageInfo` (`hasNextPage`, `endCursor`). Works consistently for infinite scroll and real-time feeds.

**Hindi Recall:** **Offset pagination** (`limit`/`offset`) simple hai par real-time data mein rows skip/duplicate ho sakti hain. **Cursor-based pagination (Relay Connection)** `after` cursor aur `pageInfo.hasNextPage` use karta hai — infinite scroll ke liye best hai.

### 8. [GQ08. Error Handling in GraphQL (`errors` Array, Partial Data & Error Codes)](../Backend/GraphQL/Answers/GQ08%20-%20Error%20Handling%20in%20GraphQL.md)
Unlike REST (which uses `404`/`401`/`500` HTTP status codes), GraphQL usually returns **HTTP `200 OK`** with a JSON body containing `{ data, errors }`:
- **Partial Data:** If one field fails, GraphQL sets that field to `null`, adds details to `errors`, and still returns the rest of `data`!
- **Custom Error Codes:** Throw `GraphQLError` with `extensions.code` (e.g., `UNAUTHENTICATED`, `FORBIDDEN`, `BAD_USER_INPUT`).
- **Production Tip:** Mask internal stack traces in production using `formatError`.

**Hindi Recall:** GraphQL mein aksar HTTP `200 OK` ke saath `{ data, errors }` return hota hai, jahan ek field fail hone par bhi baaki `data` mil sakta hai (partial data). Custom errors ke liye `GraphQLError` + `extensions.code` use karte hain.

### 9. [GQ09. Caching in GraphQL (Normalized Cache & Persisted Queries)](../Backend/GraphQL/Answers/GQ09%20-%20Caching%20in%20GraphQL%20(Normalized%20Cache%20and%20Persisted%20Queries).md)
Because GraphQL sends `POST /graphql` requests, standard **HTTP GET / CDN caching doesn't work out of the box**. GraphQL solves caching via:
1. **Client-Side Normalized Cache (Apollo Client / Relay / Urql):** Stores each entity by `__typename + id` (`User:101`) in a flat graph so updating a user in one query automatically updates it everywhere in the UI.
2. **Automatic Persisted Queries (APQ):** Client sends a short SHA-256 **query hash** via `GET` instead of the full query string, enabling CDN/browser caching and smaller payloads.
3. **Server-Side / Redis Caching:** Cache expensive resolver results in Redis or use `@cacheControl` directives.

**Hindi Recall:** `POST /graphql` par normal HTTP caching nahi chalti, isliye GraphQL mein **Normalized Client Cache** (`__typename + id`, jaise Apollo Client), **Persisted Queries (APQ)** (`GET` + query hash CDN ke liye), aur server par **Redis caching** use hoti hai.

### 10. [GQ10. Authentication, Authorization & Query Depth Limiting](../Backend/GraphQL/Answers/GQ10%20-%20Authentication%2C%20Authorization%20and%20Query%20Depth%20Limiting.md)
- **Authentication:** Verify the JWT/session cookie in the GraphQL **`context`** function once per request and attach `user` to `context`.
- **Authorization:** Enforce permissions inside resolvers (or schema directives like `@auth(requires: ADMIN)`) — **never** trust client arguments alone.
- **Security (DoS Protection):** Since clients can craft deeply nested queries (`user { posts { author { posts { ... } } } }`), protect the server with:
  1. **Query Depth Limiting** (e.g., max depth `5`)
  2. **Query Complexity / Cost Analysis**
  3. **Disable Introspection** in production

**Hindi Recall:** GraphQL mein **Authentication** `context` mein JWT verify karke hoti hai, aur **Authorization** resolvers/directives mein check hoti hai. Deep nested DoS attacks rokne ke liye **Query Depth Limiting**, **Complexity Analysis**, aur production mein **Introspection disable** karte hain.

### 11. [GQ11. GraphQL with Node.js, Express & Apollo Server](../Backend/GraphQL/Answers/GQ11%20-%20GraphQL%20with%20Node.js%2C%20Express%20and%20Apollo%20Server.md)
In Node.js/Express, **Apollo Server** (`@apollo/server`) or **GraphQL Yoga** is mounted as Express middleware (`expressMiddleware`) with `typeDefs` (schema), `resolvers`, and a per-request `context` function.

**Hindi Recall:** Node.js/Express mein **Apollo Server** (`@apollo/server`) ya **GraphQL Yoga** ko `typeDefs`, `resolvers`, aur `expressMiddleware` ke saath `/graphql` route par mount kiya jaata hai.

### 12. [GQ12. GraphQL Federation & Microservices Architecture](../Backend/GraphQL/Answers/GQ12%20-%20GraphQL%20Federation%20and%20Microservices.md)
When multiple teams own separate microservices (e.g., `Users` service, `Orders` service), **GraphQL Federation** (Apollo Federation) combines their independent schemas (**subgraphs**) into a single unified **supergraph** exposed through one **GraphQL Gateway / Router**.
- Each service owns its own types and extends shared entities using `@key(fields: "id")`.
- Clients still query one `/graphql` endpoint without knowing about internal microservices.

**Hindi Recall:** Microservices mein **GraphQL Federation** alag-alag services ke schemas (**subgraphs**) ko ek unified **supergraph** gateway mein jodta hai. Har service `@key` se apni entities own/extend karti hai aur client ko ek hi `/graphql` endpoint milta hai.

