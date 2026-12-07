# DN2. Docker Networking (Bridge, Host, None)

**Interview Answer (Simple):**
Docker networking lets containers talk to each other and to the outside world securely. The default is the **Bridge** network, which gives each container its own private IP and isolates them from the host. **Host** network removes isolation and shares the host's network directly for maximum performance, while **None** disables all networking for complete isolation.

**Key Points:**
- **Bridge (default):** Containers get private IPs; user-defined bridges support DNS by container name.
- **Host:** Container shares host IP and ports directly (no `-p` mapping needed, Linux only).
- **None:** Completely isolates the container with no internet or container-to-container access.
- Always create a custom bridge network in multi-container setups for name-based DNS.

**Example:**
```bash
# Create a custom bridge network
docker network create app-net

# Run containers on the same network
docker run -d --name mongo --network app-net mongo:7
docker run -d --name api --network app-net my-node-app
```

**Hindi Summary:**
Docker networking se containers aapas mein aur bahar ke network se connect hote hain.
**Bridge** default network hai jisme containers ko private IP milti hai aur woh isolated rehte hain.
**Host** network mein container seedha host ka network use karta hai, aur **None** mein koi network nahi hota.
