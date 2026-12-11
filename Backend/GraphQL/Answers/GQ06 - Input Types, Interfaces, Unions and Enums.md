# GQ06. Input Types, Interfaces, Unions & Enums in GraphQL

**Interview Answer (Simple):**
- **`input` Type:** Special object type used only as **arguments** in Queries/Mutations (`input CreateUserInput { name: String! }`). Regular `type` cannot be used as an input.
- **`enum`:** Restricts a field to a fixed set of allowed values (`enum Role { ADMIN USER }`).
- **`interface`:** Abstract type defining shared fields that multiple object types must implement (requires `__resolveType`).
- **`union`:** Represents one of several distinct object types that don't share common fields (`union SearchResult = User | Post`), queried using inline fragments (`... on User`).

**Example:**
```graphql
enum Role { ADMIN USER }

input CreateUserInput {
  name: String!
  role: Role = USER
}

union SearchResult = User | Post
```

**Hindi Summary:**
Mutation arguments ke liye **`input`** type use hota hai, fixed options ke liye **`enum`**, shared fields ke liye **`interface`**, aur alag-alag return types (jaise `User | Post`) ke liye **`union`** + inline fragments (`... on User`) use hote hain.
