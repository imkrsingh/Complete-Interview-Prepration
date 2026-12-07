# DP4. Debugging Containers (docker logs, exec, inspect, stats)

**Interview Answer (Simple):**
When a container misbehaves or crashes, Docker gives us four main debugging commands. We use `docker logs` to read console output and errors, and `docker exec -it` to open a shell inside a running container. For deeper issues, `docker inspect` shows the full JSON config (IPs, mounts, env vars), and `docker stats` shows live CPU and memory usage.

**Key Points:**
- `docker logs -f <name>` — Stream stdout/stderr logs to see app errors.
- `docker exec -it <name> sh` — Open an interactive shell inside the container.
- `docker inspect <name>` — View container IP, volumes, env vars, and exit codes.
- `docker stats` — Monitor live CPU, RAM, and network usage.

**Example:**
```bash
docker logs -f --tail 100 my-api
docker exec -it my-api sh
docker inspect my-api
docker stats --no-stream
```

**Hindi Summary:**
Container debug karne ke liye char main commands use hote hain: `logs`, `exec`, `inspect`, aur `stats`.
`docker logs` se app ke errors dekhte hain aur `docker exec -it` se container ke andar shell khol kar files check karte hain.
`docker inspect` se IP aur config milti hai, aur `docker stats` se live CPU aur RAM usage dikhta hai.
