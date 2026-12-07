# DN4. What is Docker Compose and why use it

**Interview Answer (Simple):**
Docker Compose is a tool for defining and running multi-container applications using a single YAML file (`docker-compose.yml`). Instead of typing long `docker run` commands for your Node.js API, MongoDB, and Redis one by one, you describe all services, networks, and volumes in one place. Then you can start or stop the entire stack with a single command: `docker compose up` or `docker compose down`.

**Key Points:**
- Manages multiple containers (API, DB, Cache) from one `docker-compose.yml` file.
- Automatically creates a shared network so services can talk by name.
- Simplifies environment variables, port mappings, and volume mounts.
- One-command startup (`docker compose up -d`) and teardown (`docker compose down`).

**Example:**
```bash
# Start all services in background
docker compose up -d

# View logs of all services
docker compose logs -f

# Stop and remove containers + network
docker compose down
```

**Hindi Summary:**
Docker Compose ek tool hai jo multiple containers (jaise Node + Mongo + Redis) ko ek single `docker-compose.yml` file se manage karta hai.
Alag-alag `docker run` commands chalane ki jagah aap ek hi command `docker compose up` se poora stack start kar sakte hain.
Yeh automatically shared network aur volumes bhi setup kar deta hai.
