# GQ02. GraphQL Schema, SDL, Scalar Types & Non-Null (`!`)

**Interview Answer (Simple):**
The **GraphQL Schema** is a strongly typed contract between client and server, written using **SDL (Schema Definition Language)**:
- **Built-in Scalar Types:** `Int`, `Float`, `String`, `Boolean`, `ID` (unique identifier).
- **Object Types:** Custom entities like `type User { id: ID!, name: String! }`.
- **Non-Null (`!`):** Guarantees the field cannot return `null` (`name: String!` is required; `[String!]!` means a non-null list of non-null strings).
- **Root Types:** `Query` (reads), `Mutation` (writes), and `Subscription` (real-time).

**Example:**
```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Query {
  user(id: ID!): User
}
```

**Hindi Summary:**
**GraphQL Schema (SDL)** client aur server ke beech ek strict type contract hota hai. Isme built-in scalars (`Int`, `Float`, `String`, `Boolean`, `ID`), custom object types, aur **`!`** (non-null guarantee) use hota hai.
