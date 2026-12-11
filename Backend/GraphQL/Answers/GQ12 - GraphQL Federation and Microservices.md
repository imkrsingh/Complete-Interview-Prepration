# GQ12. GraphQL Federation & Microservices Architecture

**Interview Answer (Simple):**
When multiple teams own separate microservices (e.g., `Users` service, `Orders` service), **GraphQL Federation** (Apollo Federation) combines their independent schemas (**subgraphs**) into a single unified **supergraph** exposed through one **GraphQL Gateway / Router**.
- Each service owns its own types and extends shared entities using `@key(fields: "id")`.
- Clients still query one `/graphql` endpoint without knowing about internal microservices.

**Example:**
```graphql
# Users Subgraph
type User @key(fields: "id") {
  id: ID!
  name: String!
}

# Orders Subgraph extends User without owning Users DB
type User @key(fields: "id") {
  id: ID!
  orders: [Order!]!
}
```

**Hindi Summary:**
Microservices mein **GraphQL Federation** alag-alag services ke schemas (**subgraphs**) ko ek unified **supergraph** gateway mein jodta hai. Har service `@key` se apni entities own/extend karti hai aur client ko ek hi `/graphql` endpoint milta hai.
