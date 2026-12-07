# DF6. Common Docker Commands Cheat Sheet

**Interview Answer (Simple):**
In daily work, we use a small set of Docker CLI commands to build images, run containers, inspect logs, and clean up unused resources. Knowing the lifecycle commands—like `build`, `run`, `ps`, `logs`, `exec`, and `stop`—covers almost 90% of day-to-day Docker usage. We also use `docker system prune` to free up disk space from old images and stopped containers.

**Key Points:**
- `docker build -t app .` — Build an image from a Dockerfile.
- `docker run -d -p 3000:3000 app` — Run a container in the background.
- `docker ps -a` — List running and stopped containers.
- `docker logs -f <id>` & `docker exec -it <id> sh` — View logs or open a shell.
- `docker stop <id>` / `docker rm <id>` — Stop and remove a container.

**Example:**
```bash
docker build -t api:v1 .
docker run -d --name my-api -p 3000:3000 api:v1
docker logs -f my-api
docker exec -it my-api sh
docker stop my-api && docker rm my-api
```

**Hindi Summary:**
Daily Docker kaam mein `build`, `run`, `ps`, `logs`, `exec`, aur `stop` sabse zyada use hote hain.
`logs` se output dekhte hain aur `exec -it` se chalte hue container ke andar shell khol sakte hain.
Unused images aur containers hatane ke liye `docker system prune` use karte hain.
