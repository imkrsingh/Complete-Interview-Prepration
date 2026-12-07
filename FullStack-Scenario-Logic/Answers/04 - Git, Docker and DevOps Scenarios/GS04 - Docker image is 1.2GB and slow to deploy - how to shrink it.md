# GS4. Docker image is 1.2GB and slow to deploy - how to shrink it

**Interview Answer (Simple):**
To shrink a 1.2GB image, I switch from a heavy base image like `node:18` to `node:18-alpine` or `slim`, and use a multi-stage build. In the first stage I install all dependencies and build the app, and in the second stage I copy only the build output and production dependencies. I also add a `.dockerignore` file so `node_modules`, `.git`, and logs are never copied into the image.

**Key Points:**
- Use lightweight base images like `node:20-alpine` or `distroless`.
- Use multi-stage builds to drop devDependencies and build tools.
- Add `.dockerignore` for `node_modules`, `.git`, `.env`, and test files.
- Combine `RUN` commands and clean package caches in the same layer.

**Example:**
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY package*.json ./
RUN npm ci --omit=dev
CMD ["node", "dist/index.js"]
```

**Hindi Summary:**
Image chhoti karne ke liye `alpine` base image aur multi-stage build use karo taaki sirf production code aur `dist` final image mein jaye. Saath hi `.dockerignore` mein `node_modules` aur `.git` zaroor daalo.
