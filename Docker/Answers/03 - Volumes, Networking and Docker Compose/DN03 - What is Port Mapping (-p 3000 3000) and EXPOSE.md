# DN3. What is Port Mapping (-p 3000:3000) and EXPOSE

**Interview Answer (Simple):**
`EXPOSE 3000` in a Dockerfile is mainly documentation—it tells developers which port the app listens on inside the container, but it does not open the port to your machine. To actually access the app from your browser or host machine, you must use `-p` (port mapping) when running the container. For example, `-p 8080:3000` forwards traffic from port `8080` on your host to port `3000` inside the container.

**Key Points:**
- `EXPOSE` only documents the internal container port; it doesn't publish it.
- `-p HOST_PORT:CONTAINER_PORT` actually maps and opens the port to the host.
- Left side is your machine's port; right side is the app's port inside the container.
- You can run multiple containers on the same internal port `3000` by mapping them to different host ports (`3001:3000`, `3002:3000`).

**Example:**
```bash
# Map host port 8080 to container port 3000
docker run -d -p 8080:3000 my-node-app

# Access in browser: http://localhost:8080
```

**Hindi Summary:**
Dockerfile mein `EXPOSE 3000` sirf ek documentation hoti hai jo batati hai ki app kis port pe chal rahi hai.
Asli mein bahar se access karne ke liye `docker run` mein `-p 8080:3000` (port mapping) lagana padta hai.
Left side host (laptop/server) ka port hota hai aur right side container ke andar ka port hota hai.
