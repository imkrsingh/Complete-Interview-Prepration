# DI3. Difference between CMD and ENTRYPOINT

**Interview Answer (Simple):**
`ENTRYPOINT` defines the main executable that always runs when the container starts, while `CMD` provides default arguments that can be easily overridden from the command line. If you only use `CMD`, passing a command to `docker run` replaces it completely. Together, `ENTRYPOINT` sets the fixed command (like `node`), and `CMD` sets the default argument (like `server.js`).

**Key Points:**
- `CMD` sets a default command or arguments and is easily overridden by `docker run`.
- `ENTRYPOINT` sets the main executable that cannot be easily overridden.
- When combined, `CMD` acts as default arguments passed to `ENTRYPOINT`.
- Always use exec form `["node", "app.js"]` so signals like `SIGTERM` work properly.

**Example:**
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY . .
ENTRYPOINT ["node"]
CMD ["server.js"]
# docker run my-app          -> runs: node server.js
# docker run my-app worker.js -> runs: node worker.js
```

**Hindi Summary:**
`ENTRYPOINT` woh main command set karta hai jo container start hote hi hamesha chalti hai.
`CMD` default arguments deta hai jinhe `docker run` ke time easily override kiya ja sakta hai.
Dono ko saath use karne par `ENTRYPOINT` fixed command banta hai aur `CMD` uske default arguments.
