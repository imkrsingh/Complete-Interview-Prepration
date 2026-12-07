# GS5. Container keeps restarting (CrashLoop) - how do you debug

**Interview Answer (Simple):**
When a container keeps restarting, I first check the logs of the crashed instance and inspect its exit code. Exit code `137` usually means Out Of Memory (OOMKilled), while exit code `1` means an application error like a missing env var or failed DB connection. If it crashes too fast to exec into, I override the entrypoint with `sh` to test the startup command manually.

**Key Points:**
- Check previous crash logs (`docker logs` or `kubectl logs --previous`).
- Inspect exit code (`137` = OOMKilled, `1` = app crash, `127` = command not found).
- Verify liveness/readiness probe timeouts and resource memory limits.
- Override entrypoint (`docker run -it --entrypoint sh <image>`) to debug startup.

**Example:**
```bash
docker ps -a
docker logs --tail 50 my-container
docker inspect my-container --format='{{.State.ExitCode}} {{.State.OOMKilled}}'
kubectl describe pod my-pod
```

**Hindi Summary:**
Sabse pehle `logs --previous` aur exit code check karo—`137` matlab memory kam padi (OOMKilled) aur `1` matlab app crash hui. Agar container turant band ho raha hai toh entrypoint override karke manually start command chalao.
