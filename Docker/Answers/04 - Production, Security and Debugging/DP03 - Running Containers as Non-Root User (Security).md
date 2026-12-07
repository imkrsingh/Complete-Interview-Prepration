# DP3. Running Containers as Non-Root User (Security)

**Interview Answer (Simple):**
By default, processes inside a Docker container run as `root`, which is a security risk—if an attacker exploits your Node.js app and escapes the container, they could gain root privileges on the host. To prevent this, we use the `USER` instruction in the Dockerfile to run the app as a non-root user. Official Node.js images already include a built-in `node` user specifically for this purpose.

**Key Points:**
- Default container user is `root` (UID 0), which increases security risk.
- Use `USER node` (in official Node images) or create a custom user with `adduser`.
- Set proper file ownership using `COPY --chown=node:node . .`.
- Follows the Principle of Least Privilege in production.

**Example:**
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY --chown=node:node package*.json ./
RUN npm ci --omit=dev
COPY --chown=node:node . .
USER node
CMD ["node", "server.js"]
```

**Hindi Summary:**
By default Docker container ke andar app `root` user se chalta hai, jo security ke liye risky hota hai.
Agar koi app hack kar le, toh root access hone se host server ko bhi nuksan ho sakta hai.
Isliye Dockerfile mein `USER node` aur `COPY --chown=node:node` lagakar app ko non-root user se chalate hain.
