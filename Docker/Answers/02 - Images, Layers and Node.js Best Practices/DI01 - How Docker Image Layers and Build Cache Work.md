# DI1. How Docker Image Layers and Build Cache Work

**Interview Answer (Simple):**
Each instruction in a Dockerfile creates a read-only layer stacked on top of the previous one. When you rebuild an image, Docker checks if an instruction or its files have changed; if not, it reuses the cached layer instead of running it again. In Node.js, we copy `package.json` and run `npm install` before copying our source code, so code changes don't re-trigger dependency installation.

**Key Points:**
- Each Dockerfile instruction (`FROM`, `COPY`, `RUN`) creates a cached layer.
- If a layer changes, Docker rebuilds that layer and every layer after it.
- Put rarely changing steps (dependencies) at the top, and code (`COPY . .`) at the bottom.
- Proper layer ordering turns a 2-minute build into a 2-second rebuild.

**Example:**
```dockerfile
FROM node:20-alpine
WORKDIR /app
# Cached unless package.json changes
COPY package*.json ./
RUN npm ci
# Rebuilt only when app code changes
COPY . .
CMD ["node", "server.js"]
```

**Hindi Summary:**
Dockerfile ki har instruction ek alag read-only layer banati hai aur Docker use cache karke rakhta hai.
Agar koi layer change nahi hui, toh Docker cache se reuse kar leta hai, par ek layer badalne par uske baad ki saari layers rebuild hoti hain.
Isliye Node.js mein pehle `package.json` copy karke `npm ci` chalate hain aur baad mein code copy karte hain.
