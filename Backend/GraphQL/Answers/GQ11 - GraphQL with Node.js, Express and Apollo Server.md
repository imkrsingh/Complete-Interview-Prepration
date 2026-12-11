# GQ11. GraphQL with Node.js, Express & Apollo Server

**Interview Answer (Simple):**
In Node.js/Express, **Apollo Server** (`@apollo/server`) or **GraphQL Yoga** is mounted as Express middleware (`expressMiddleware`) with `typeDefs` (schema), `resolvers`, and a per-request `context` function.

**Example:**
```js
import express from "express";
import { ApolloServer } from "@apollo/server";
import { expressMiddleware } from "@apollo/server/express4";

const typeDefs = `#graphql
  type Query { hello: String! }
`;
const resolvers = {
  Query: { hello: () => "Hello GraphQL!" },
};

const server = new ApolloServer({ typeDefs, resolvers });
await server.start();

const app = express();
app.use("/graphql", express.json(), expressMiddleware(server));
```

**Hindi Summary:**
Node.js/Express mein **Apollo Server** (`@apollo/server`) ya **GraphQL Yoga** ko `typeDefs`, `resolvers`, aur `expressMiddleware` ke saath `/graphql` route par mount kiya jaata hai.
