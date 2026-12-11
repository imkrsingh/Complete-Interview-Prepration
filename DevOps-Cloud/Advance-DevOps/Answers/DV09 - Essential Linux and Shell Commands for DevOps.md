# DV09. Essential Linux & Shell Commands for DevOps

**Interview Answer (Simple):**
Common Linux commands used daily for debugging servers and writing automation scripts:
- **Logs & Text Processing:** `tail -f app.log`, `grep -rn "ERROR" /var/log/`, `awk`, `sed`, `jq` (JSON parsing).
- **Processes & Services:** `ps aux`, `top` / `htop`, `kill -9 <PID>`, `systemctl status/restart nginx`, `journalctl -u node-app`.
- **Networking & Ports:** `ss -tulnp` / `netstat -tulnp` (open ports), `curl -i` (test HTTP), `dig` / `nslookup` (DNS), `traceroute`.
- **Disk & Permissions:** `df -h` (disk space), `du -sh *` (folder size), `chmod` (permissions), `chown` (ownership).

**Example:**
```bash
# Find which process is listening on port 3000 and tail recent errors
ss -tulnp | grep 3000
tail -n 100 -f /var/log/app/error.log | grep -i "timeout"
```

**Hindi Summary:**
DevOps debugging ke liye daily Linux commands: logs ke liye `tail -f` aur `grep`, processes/services ke liye `ps aux`, `htop`, `systemctl`, open ports ke liye `ss -tulnp`, HTTP check ke liye `curl -i`, aur disk/permissions ke liye `df -h`, `chmod`, `chown`.
