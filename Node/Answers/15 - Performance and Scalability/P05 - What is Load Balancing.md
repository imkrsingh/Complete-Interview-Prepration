# P5. What is Load Balancing?

**Interview Answer (Simple):**
Load balancing means spreading incoming user traffic across multiple backend servers so no single server gets overloaded. A load balancer like Nginx or AWS ALB sits in front of your Node.js servers and forwards each request to a healthy instance. If one server goes down, the load balancer automatically stops sending traffic to it and routes users to the remaining servers. This improves reliability, capacity, and lets us deploy updates without downtime.

**Key Points:**
- Distributes traffic across multiple servers using rules like Round Robin or Least Connections.
- Runs health checks and skips crashed or unhealthy servers automatically.
- Handles HTTPS (SSL termination) so backend Node servers do less work.
- Clustering scales across cores on one machine; load balancing scales across multiple machines.
- Keep Node apps stateless (use JWT and Redis) so any server can handle any request.

**Example:**
```nginx
upstream node_api {
  least_conn;
  server 10.0.1.10:3000;
  server 10.0.1.11:3000;
}
```

**Hindi Summary:**
Load balancing ka matlab incoming traffic ko ek se zyada backend servers mein baantna hai taaki ek server par saara load na aaye.
Nginx ya AWS ALB jaise load balancer health checks karte hain aur agar ek server down ho jaye to traffic doosre server par bhej dete hain.
Best practice hai ki app ko stateless rakho (JWT + Redis) taaki koi bhi server kisi bhi user ki request handle kar sake.
