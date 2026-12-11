# GQ04. Resolvers, Context, Arguments & Parent Object

**Interview Answer (Simple):**
A **Resolver** is a function that actually fetches/computes the data for a single field in the schema. Every resolver receives **4 parameters**: `(parent, args, context, info)`:
1. **`parent` (or `root`):** Result returned by the parent field's resolver (used in nested fields like `User.posts`).
2. **`args`:** Arguments passed in the query (`user(id: "1")` -> `args.id`).
3. **`context`:** Shared per-request object (holds authenticated `user`, DB connection, DataLoaders).
4. **`info`:** AST/execution metadata about the query (selected fields, schema info).

**Example:**
```js
const resolvers = {
  Query: {
    user: (_, { id }, { db }) => db.users.findById(id),
  },
  User: {
    posts: (parent, _, { db }) => db.posts.findByUser(parent.id),
  },
};
```

**Hindi Summary:**
**Resolver** ek function hai jo schema ki field ke liye actual data laata hai. Isme 4 arguments milte hain: **`parent`** (outer field ka result), **`args`** (query inputs), **`context`** (per-request auth user/DB/DataLoader), aur **`info`** (query metadata).
