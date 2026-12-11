# DN6. How Containers Talk to Each Other by Service Name

**Interview Answer (Simple):**
When containers run on the same Docker Compose network or a user-defined bridge network, Docker runs an internal DNS server. This DNS automatically resolves each container's or service's name to its private IP address. That is why in a Node.js app we connect to `mongodb://mongo:27017` instead of `localhost`, because `localhost` inside a container refers only to that container itself.

**Key Points:**
- Docker provides built-in DNS on custom bridge networks and Docker Compose networks.
- Service names (like `mongo` or `redis`) resolve directly to container private IPs.
- Never use `localhost` to connect from one container to another.
- The default `bridge` network does NOT support name resolution—always use a custom bridge or Compose.

**Example:**
```javascript
// Inside Node.js container:
// WRONG: localhost points to the Node container itself
// const url = "mongodb://localhost:27017/mydb";

// RIGHT: 'mongo' resolves via Docker's internal DNS
const url = "mongodb://mongo:27017/mydb";
```

**Hindi Summary:**
Jab containers ek hi Docker Compose ya custom bridge network pe hote hain, toh Docker ka internal DNS service name ko IP mein convert karta hai.
Isliye Node.js container se database connect karne ke liye `localhost` nahi, balki service name (jaise `mongo`) use karte hain.
Container ke andar `localhost` sirf usi container ko point karta hai, host ya doosre container ko nahi.
