# MSC2. Authentication, RBAC and TLS-SSL in MongoDB

**Interview Answer (Simple):**
Securing MongoDB starts with enabling authentication (SCRAM-SHA-256 by default) so no client can connect without valid credentials. Role-Based Access Control (RBAC) follows the least-privilege principle by giving each app user only the roles it needs, like `readWrite` on one database instead of root access. Finally, TLS/SSL encrypts all traffic between your Node.js app and MongoDB (and between replica nodes) so passwords and data cannot be sniffed on the network.

**Key Points:**
- Enable `security.authorization: enabled` in `mongod.conf` (Atlas enables it by default).
- Use SCRAM-SHA-256 or x.509 certificates for authentication, and rotate credentials regularly.
- Grant app users `readWrite` on a specific database rather than `dbOwner` or `root`.
- Enforce `tls=true` in connection strings and restrict network access with IP allowlists or VPC peering.

**Example:**
```js
// Connect using SCRAM auth and TLS enabled
await mongoose.connect(
  "mongodb+srv://appUser:strongPass@cluster0.mongodb.net/shop?tls=true&authSource=admin"
);
```

**Hindi Summary:**
MongoDB security ke teen main pillars hain: Authentication (SCRAM-SHA-256 se login), RBAC (har app user ko sirf zaroori database permissions dena), aur TLS/SSL (network par jaane wale data aur passwords ko encrypt rakhna). Production me IP allowlist ya VPC bhi zaroor lagate hain.
