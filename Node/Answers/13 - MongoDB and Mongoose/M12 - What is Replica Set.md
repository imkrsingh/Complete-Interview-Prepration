# M12. What is Replica Set?

**Interview Answer (Simple):**
A Replica Set is a group of MongoDB servers that all store copies of the same data for high availability and automatic backup.
One server acts as the **Primary** and handles all writes, while the other servers act as **Secondaries** and copy changes continuously.
If the Primary crashes, the remaining servers hold a quick election and automatically promote a Secondary to become the new Primary.
This keeps your application running with almost zero downtime even if a server fails.

**Key Points:**
- **Primary** receives all writes and records them in a log called the **oplog**.
- **Secondaries** read the oplog and stay in sync; they can also serve read queries if configured.
- Nodes send **heartbeats** every 2 seconds; failover happens automatically via majority vote (~10–12 seconds).
- An **Arbiter** only votes to break ties and stores no data (prefer 3 data-bearing nodes in production).
- Replica Sets are required for MongoDB **transactions** and **change streams**.

**Hindi Summary:**
Replica Set MongoDB servers ka ek group hai jisme har server par same data ki copy rehti hai.
Ek Primary node writes leta hai aur Secondaries usko copy karte hain; Primary down hone par automatic failover ho jaata hai.
High availability aur MongoDB transactions ke liye Replica Set zaroori hota hai.
