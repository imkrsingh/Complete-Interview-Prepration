# DN1. What are Docker Volumes vs Bind Mounts

**Interview Answer (Simple):**
Containers are ephemeral, meaning their data is lost when the container is deleted, so we use Volumes or Bind Mounts to persist data. Docker Volumes are fully managed by Docker in its own storage area and are the best choice for databases in production. Bind Mounts link a specific folder on your host machine directly into the container, which is great in development for live code reloading.

**Key Points:**
- **Docker Volume:** Managed by Docker, OS-independent, ideal for production DB data.
- **Bind Mount:** Maps a host path (like `./src`) into the container, ideal for local dev.
- Data in a volume survives even if you stop and remove the container.
- Multiple containers can safely share a named volume.

**Example:**
```bash
# Named Volume (for database persistence)
docker run -d -v mongo_data:/data/db mongo:7

# Bind Mount (for live reload in local dev)
docker run -d -v $(pwd):/app -p 3000:3000 my-node-app
```

**Hindi Summary:**
Container delete hone par uska data chala jata hai, isliye data save rakhne ke liye Volumes ya Bind Mounts use karte hain.
Docker Volume ko Docker khud manage karta hai aur yeh production databases ke liye best hota hai.
Bind Mount aapke local folder ko container se jodta hai, jo development mein live code reload ke kaam aata hai.
