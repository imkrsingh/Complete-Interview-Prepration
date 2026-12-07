# DN5. Writing docker-compose.yml for Node + MongoDB + Redis

**Interview Answer (Simple):**
In `docker-compose.yml`, we define three services under `services:`: our `api` (built from the local Dockerfile), `mongo`, and `redis`. We use `depends_on` so the database and cache start before the API, and we attach a named volume to MongoDB so database records aren't lost on restart. Inside the Node app, we connect using the service names `mongo` and `redis` instead of `localhost`.

**Key Points:**
- `build: .` builds the Node.js service from the local Dockerfile.
- `depends_on` controls service startup order.
- Named volume `mongo_data` persists MongoDB data across restarts.
- Environment variables pass connection strings like `mongodb://mongo:27017/app`.

**Example:**
```yaml
services:
  api:
    build: .
    ports: ["3000:3000"]
    environment:
      - MONGO_URL=mongodb://mongo:27017/app
      - REDIS_URL=redis://redis:6379
    depends_on: [mongo, redis]
  mongo:
    image: mongo:7
    volumes: ["mongo_data:/data/db"]
  redis:
    image: redis:7-alpine
volumes:
  mongo_data:
```

**Hindi Summary:**
`docker-compose.yml` mein hum `api`, `mongo`, aur `redis` ko alag-alag `services` ke roop mein define karte hain.
MongoDB ka data safe rakhne ke liye `volumes` lagate hain aur startup order ke liye `depends_on` use karte hain.
Node app ke env variables mein `localhost` ki jagah service name `mongo` aur `redis` likhte hain.
