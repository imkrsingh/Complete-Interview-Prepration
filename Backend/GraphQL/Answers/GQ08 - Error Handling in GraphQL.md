# GQ08. Error Handling in GraphQL (`errors` Array, Partial Data & Error Codes)

**Interview Answer (Simple):**
Unlike REST (which uses `404`/`401`/`500` HTTP status codes), GraphQL usually returns **HTTP `200 OK`** with a JSON body containing `{ data, errors }`:
- **Partial Data:** If one field fails, GraphQL sets that field to `null`, adds details to `errors`, and still returns the rest of `data`!
- **Custom Error Codes:** Throw `GraphQLError` with `extensions.code` (e.g., `UNAUTHENTICATED`, `FORBIDDEN`, `BAD_USER_INPUT`).
- **Production Tip:** Mask internal stack traces in production using `formatError`.

**Example:**
```js
import { GraphQLError } from "graphql";

throw new GraphQLError("You must be logged in", {
  extensions: { code: "UNAUTHENTICATED" },
});
```

**Hindi Summary:**
GraphQL mein aksar HTTP `200 OK` ke saath `{ data, errors }` return hota hai, jahan ek field fail hone par bhi baaki `data` mil sakta hai (partial data). Custom errors ke liye `GraphQLError` + `extensions.code` use karte hain.
