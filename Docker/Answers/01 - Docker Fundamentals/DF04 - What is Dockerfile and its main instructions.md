# DF4. What is Dockerfile and its main instructions

**Interview Answer (Simple):**
A Dockerfile is a plain text file that contains step-by-step instructions to build a Docker image. It tells Docker which base OS or runtime to start from, which files to copy, what dependencies to install, and which command to run when the container starts. Every instruction in a Dockerfile creates a new layer in the image.

**Key Points:**
- `FROM`: Sets the base image (e.g., `node:20-alpine`).
- `WORKDIR`: Sets the working directory inside the container.
- `COPY`: Copies files from your computer into the image.
- `RUN`: Executes commands during build (like `npm install`).
- `CMD` / `EXPOSE`: Sets the startup command and documents the port.

**Example:**
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

**Hindi Summary:**
Dockerfile ek simple text file hoti hai jisme Docker image banane ke step-by-step rules likhe hote hain.
Isme `FROM`, `WORKDIR`, `COPY`, `RUN`, aur `CMD` jaise main instructions hote hain.
Docker is file ko padh kar automatic image build kar deta hai.
