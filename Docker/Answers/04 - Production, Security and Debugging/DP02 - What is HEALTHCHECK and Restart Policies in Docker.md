# DP2. What is HEALTHCHECK and Restart Policies in Docker

**Interview Answer (Simple):**
`HEALTHCHECK` is a Dockerfile instruction that periodically runs a command (like hitting `/health`) to verify that your app is actually working, not just that the process is running. Restart policies (like `--restart unless-stopped`) tell Docker what to do if a container crashes or the server reboots. Together, they keep production services reliable and self-healing.

**Key Points:**
- `HEALTHCHECK` checks app readiness (marks container `healthy` or `unhealthy`).
- `--restart no` (default): Never restart automatically.
- `--restart on-failure`: Restart only if container exits with a non-zero error code.
- `--restart unless-stopped` / `always`: Automatically restart after crashes or server reboots.

**Example:**
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1
```
```bash
docker run -d --restart unless-stopped -p 3000:3000 my-app
```

**Hindi Summary:**
`HEALTHCHECK` Dockerfile mein lagate hain taaki Docker check kar sake ki app sach mein respond kar raha hai ya hang ho gaya hai.
Restart policies (jaise `--restart unless-stopped`) batati hain ki container crash hone ya server reboot hone par use dobara start karna hai ya nahi.
Dono milkar production app ko self-healing aur reliable banate hain.
