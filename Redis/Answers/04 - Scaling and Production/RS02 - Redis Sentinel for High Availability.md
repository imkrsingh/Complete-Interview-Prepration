# RS2. Redis Sentinel for High Availability

**Interview Answer (Simple):**
Redis Sentinel is a monitoring and automatic failover system for Master-Replica Redis setups. Multiple Sentinel processes (usually 3 or more) watch the Master; if a quorum agrees the Master is down, they automatically promote a healthy Replica to be the new Master and notify clients like `ioredis` of the new address.

**Key Points:**
- **Automatic Failover:** Eliminates manual intervention when the Master crashes.
- **Quorum (Odd number):** Run at least 3 Sentinels on separate machines to avoid split-brain.
- **Service Discovery:** Clients ask Sentinel for the current Master IP instead of hardcoding it.
- **No Sharding:** Sentinel gives High Availability, not horizontal data partitioning (use Cluster for that).

**Example:**
```js
const redis = new Redis({
  sentinels: [
    { host: '10.0.0.11', port: 26379 },
    { host: '10.0.0.12', port: 26379 },
    { host: '10.0.0.13', port: 26379 },
  ],
  name: 'mymaster',
});
```

**Hindi Summary:**
Redis Sentinel Master-Replica setup ko monitor karta hai aur Master down hone par automatically ek Replica ko naya Master bana deta hai.
Split-brain se bachne ke liye kam se kam 3 Sentinels chalate hain, aur `ioredis` ko Sentinel list de dete hain.
