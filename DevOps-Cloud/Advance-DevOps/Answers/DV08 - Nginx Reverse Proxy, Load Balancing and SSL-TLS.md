# DV08. Nginx Reverse Proxy, Load Balancing, Rate Limiting & SSL/TLS

**Interview Answer (Simple):**
**Nginx** sits in front of application servers (like Node.js) as a **reverse proxy**:
- **Reverse Proxy:** Forwards client requests to backend servers (`proxy_pass http://localhost:3000`) while hiding backend ports/topology.
- **Load Balancing:** Distributes requests across multiple backend instances (Round Robin, Least Connections, IP Hash).
- **SSL/TLS Termination:** Handles HTTPS encryption/decryption (e.g., with Let's Encrypt certificates) so Node stays fast on HTTP internally.
- **Caching, Gzip & Rate Limiting:** Serves static files directly, compresses responses, and blocks abusive traffic (`limit_req_zone`).

**Example:**
```nginx
server {
  listen 443 ssl;
  server_name api.example.com;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
```

**Hindi Summary:**
**Nginx Reverse Proxy** clients aur Node.js backend ke beech khada hota hai: yeh HTTPS/SSL handle karta hai, multiple backend instances par load balance karta hai, static files serve karta hai, aur rate limiting lagata hai.
