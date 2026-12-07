# DI6. Writing a Production Dockerfile for Node.js

**Interview Answer (Simple):**
A production-ready Node.js Dockerfile focuses on small size, fast builds, and security. We start with an Alpine base image, set `NODE_ENV=production`, copy `package*.json` first for layer caching, and install only production dependencies using `npm ci --omit=dev`. Finally, we switch to the built-in non-root `node` user and use exec-form `CMD` so the app handles shutdown signals cleanly.

**Key Points:**
- Use pinned Alpine version (`node:20-alpine`) for stability and small size.
- Copy `package*.json` before source code to maximize build cache hits.
- Set `ENV NODE_ENV=production` and run `npm ci --omit=dev`.
- Run as non-root `USER node` and use `CMD ["node", "server.js"]`.

**Example:**
```dockerfile
FROM node:20-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --chown=node:node . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

**Hindi Summary:**
Production Node.js Dockerfile mein hum size, speed, aur security teenon ka dhyaan rakhte hain.
Isme `node:20-alpine`, `NODE_ENV=production`, `npm ci --omit=dev`, aur cache ke liye pehle `package.json` copy karte hain.
Security ke liye `USER node` (non-root) set karte hain aur exec form mein `CMD` chalate hain.
