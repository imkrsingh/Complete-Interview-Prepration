# MS1. What is a Replica Set and Automatic Failover

**Interview Answer (Simple):**
A replica set is a group of `mongod` instances that store the exact same dataset to provide high availability and redundancy. It has one primary node that accepts all writes, and multiple secondary nodes that continuously copy data from the primary. If the primary goes down or loses network contact, the remaining nodes hold an election and automatically promote a secondary to be the new primary, usually within a few seconds.

**Key Points:**
- Minimum recommended setup is 3 nodes (1 primary + 2 secondaries) so a majority vote works.
- Heartbeats are sent every 2 seconds; if a primary misses heartbeats (default 10s), an election starts.
- An arbiter node can vote in elections without storing data, useful only for breaking ties.
- Once the old primary comes back online, it rejoins as a secondary and syncs any missed writes.

**Example:**
```js
// Connect to a replica set with automatic failover support
await mongoose.connect(
  "mongodb://node1:27017,node2:27017,node3:27017/appdb?replicaSet=rs0"
);
```

**Hindi Summary:**
Replica set `mongod` servers ka ek group hota hai jisme same data ki copies rakhi jaati hain taaki app hamesha available rahe. Ek primary node writes leta hai aur secondaries usko copy karte hain; agar primary down ho jaye toh bache hue nodes election karke ek secondary ko naya primary bana dete hain.
