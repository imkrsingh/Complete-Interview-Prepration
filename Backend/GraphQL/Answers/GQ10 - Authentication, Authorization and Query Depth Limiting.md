# GQ10. Authentication, Authorization & Query Depth Limiting

**Interview Answer (Simple):**
- **Authentication:** Verify the JWT/session cookie in the GraphQL **`context`** function once per request and attach `user` to `context`.
- **Authorization:** Enforce permissions inside resolvers (or schema directives like `@auth(requires: ADMIN)`) — **never** trust client arguments alone.
- **Security (DoS Protection):** Since clients can craft deeply nested queries (`user { posts { author { posts { ... } } } }`), protect the server with:
  1. **Query Depth Limiting** (e.g., max depth `5`)
  2. **Query Complexity / Cost Analysis**
  3. **Disable Introspection** in production

**Example:**
```js
// Context auth + resolver guard
const context = async ({ req }) => ({
  user: await verifyJwt(req.headers.authorization),
});

// Inside resolver
if (!context.user) throw new GraphQLError("Unauthorized", { extensions: { code: "UNAUTHENTICATED" } });
```

**Hindi Summary:**
GraphQL mein **Authentication** `context` mein JWT verify karke hoti hai, aur **Authorization** resolvers/directives mein check hoti hai. Deep nested DoS attacks rokne ke liye **Query Depth Limiting**, **Complexity Analysis**, aur production mein **Introspection disable** karte hain.
