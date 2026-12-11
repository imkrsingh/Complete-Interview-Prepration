# DI4. What is Multi-Stage Docker Build (for Node.js)

**Interview Answer (Simple):**
A multi-stage build uses multiple `FROM` statements in a single Dockerfile so you can build your app in one stage and copy only the final output into a clean, minimal image. For a TypeScript or frontend Node.js app, the first stage installs devDependencies and compiles the code, while the final stage only has production dependencies and the `dist/` folder. This shrinks image size dramatically and removes build tools and source files from production.

**Key Points:**
- Uses multiple `FROM` blocks (e.g., `AS builder` and final runtime stage).
- Keeps compilers, TypeScript, and `devDependencies` out of the final image.
- Copies only compiled artifacts (`dist/`) and production `node_modules`.
- Makes production images smaller, faster to deploy, and more secure.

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
COPY --from=builder /app/package*.json ./
RUN npm ci --omit=dev
CMD ["node", "dist/server.js"]
```

**Hindi Summary:**
Multi-stage build mein hum ek hi Dockerfile ke andar multiple `FROM` stages use karte hain.
Pehle stage mein app build/compile hoti hai, aur final stage mein sirf `dist/` aur production files copy hoti hain.
Isse devDependencies aur extra build tools production image mein nahi jaate, aur image bahut chhoti banti hai.
