# T6. What is Docker?

**Interview Answer (Simple):**
Docker is a tool that packages your application code, the Node.js runtime, and all its dependencies into one portable container. Because everything needed to run the app lives inside that container, it behaves the exact same way on your laptop, staging, and production — solving the "it works on my machine" problem. A `Dockerfile` defines how to build the image, and containers are lightweight running instances of that image. Unlike virtual machines, containers share the host OS kernel, so they start in seconds and use much less memory.

**Key Points:**
- Packages code, Node runtime, and libraries together for consistent dev and prod environments.
- `Dockerfile` is the recipe, an `Image` is the blueprint, and a `Container` is the running app.
- Much lighter and faster than Virtual Machines because containers share the host OS kernel.
- `Docker Compose` lets you run Node, MongoDB, and Redis together with one command.
- Copy `package*.json` and run `npm ci --omit=dev` before `COPY . .` to reuse build cache.

**Example:**
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "server.js"]
```

**Hindi Summary:**
Docker ek containerization tool hai jo aapke code, Node.js runtime aur saari dependencies ko ek portable container mein pack karta hai.
Isse app har machine (local, staging, production) par bilkul same chalta hai aur "works on my machine" problem khatam hoti hai.
Ye Virtual Machine se bahut fast aur halka hota hai kyunki ye host OS kernel share karta hai.
