# DI5. How to Reduce Docker Image Size (Alpine, npm ci, non-root)

**Interview Answer (Simple):**
We can reduce a Node.js Docker image from over 1 GB down to around 100–150 MB using a few simple practices. First, use a lightweight base image like `node:20-alpine` instead of the full Debian image. Second, use `npm ci --omit=dev` with a `.dockerignore` file and multi-stage builds so only production files are included.

**Key Points:**
- Use `alpine` or `slim` base images instead of full `node:20`.
- Install only production packages with `npm ci --omit=dev`.
- Add `.dockerignore` to exclude `node_modules`, `.git`, and logs.
- Use multi-stage builds and clean caches (`npm cache clean --force`).

**Example:**
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --chown=node:node . .
USER node
CMD ["node", "server.js"]
```

**Hindi Summary:**
Docker image ka size kam karne ke liye sabse pehle `node:20-alpine` jaisa chhota base image use karein.
`npm ci --omit=dev` se sirf production packages install karein aur `.dockerignore` mein `node_modules` aur `.git` daalein.
Multi-stage build aur `USER node` use karne se image fast, chhoti, aur secure banti hai.
