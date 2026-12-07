# GS3. App works on my machine but fails inside Docker container

**Interview Answer (Simple):**
This usually happens because of environment differences between my laptop and the container. First, I check container logs and shell into the container to inspect environment variables, missing system libraries, or wrong file paths like case-sensitive imports on Linux. I also verify that the app listens on `0.0.0.0` instead of `localhost` and uses exact dependency versions from lockfiles.

**Key Points:**
- Bind the server to `0.0.0.0`, not `127.0.0.1` or `localhost`.
- Check missing `.env` variables, secrets, or wrong working directory (`WORKDIR`).
- Linux containers are case-sensitive (`User.js` vs `user.js`), unlike Windows/macOS.
- Use `npm ci` with `package-lock.json` and match Node/OS versions.

**Example:**
```bash
docker logs -f my-app
docker exec -it my-app sh
env | grep PORT
# Fix in Node: app.listen(3000, '0.0.0.0')
```

**Hindi Summary:**
Local aur Docker environment alag hote hain—jaise missing env vars, Linux case-sensitivity, ya `localhost` binding. Logs check karke container ke andar shell se env aur ports verify karo, aur app ko `0.0.0.0` pe listen karwao.
