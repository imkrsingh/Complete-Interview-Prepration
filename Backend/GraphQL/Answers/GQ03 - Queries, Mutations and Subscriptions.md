# GQ03. Queries, Mutations & Subscriptions in GraphQL

**Interview Answer (Simple):**
1. **Query:** Fetches data (equivalent to REST `GET`). Multiple queries in one request run in **parallel**.
2. **Mutation:** Modifies data — create, update, or delete (equivalent to `POST`/`PUT`/`DELETE`). Multiple mutations in one request run **sequentially** to avoid race conditions.
3. **Subscription:** Maintains a persistent **WebSocket** connection so the server pushes real-time events to clients (e.g., live chat, notifications, order status).

**Example:**
```graphql
# Mutation
mutation CreateUser {
  createUser(input: { name: "Aman", email: "aman@test.com" }) {
    id
    name
  }
}

# Subscription
subscription OnNewMessage {
  messageAdded(roomId: "1") {
    id
    text
  }
}
```

**Hindi Summary:**
**Query** data padhne ke liye (parallel run hoti hain), **Mutation** data create/update/delete karne ke liye (sequential run hoti hain), aur **Subscription** WebSockets ke through real-time updates push karne ke liye use hoti hai.
