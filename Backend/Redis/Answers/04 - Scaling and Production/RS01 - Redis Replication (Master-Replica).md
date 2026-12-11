# RS1. Redis Replication (Master-Replica)

**Interview Answer (Simple):**
Redis Replication copies data from one Master (primary) node to one or more Replica nodes so you get read scaling and redundancy. All writes go to the Master, which asynchronously streams changes to Replicas, while Replicas are read-only by default and can serve read traffic. Because replication is asynchronous, a sudden Master crash can lose a tiny amount of un-replicated writes.

**Key Points:**
- **Read Scaling:** Send writes to Master and distribute heavy `GET` reads across Replicas.
- **Asynchronous by default:** Master replies to the client immediately without waiting for Replicas.
- **Full vs Partial Sync:** Initial sync sends an RDB snapshot; brief disconnects use a replication backlog buffer.
- **Failover needed:** Plain replication doesn't auto-promote a Replica—use Sentinel or Cluster for that.

**Example:**
```redis
# On the Replica server (or in redis.conf)
REPLICAOF 10.0.0.10 6379
INFO replication   # Check role:slave and master_link_status:up
```

**Hindi Summary:**
Redis Replication me saare writes Master par hote hain aur wo data asynchronously Replicas par copy hota rehta hai.
Isse read traffic Replicas par baant sakte hain aur backup ready rehta hai, par automatic failover ke liye Sentinel chahiye hota hai.
