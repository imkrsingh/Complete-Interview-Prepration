# RF4. Redis Persistence (RDB Snapshots vs AOF)

**Interview Answer (Simple):**
Even though Redis runs in RAM, it can save data to disk using RDB snapshots or AOF logs so data survives restarts. RDB takes point-in-time snapshots at intervals, which is fast to restart but can lose recent writes. AOF logs every write command, giving better durability with slightly larger files, and production setups often enable both.

**Key Points:**
- **RDB (Redis Database):** Compact binary snapshots (`SAVE` / `BGSAVE`) great for backups and fast restarts.
- **RDB Tradeoff:** Data written after the last snapshot is lost if Redis crashes.
- **AOF (Append-Only File):** Logs every write operation; with `everysec` fsync you lose at most 1 second of data.
- **Hybrid Mode:** Combining RDB + AOF gives fast restarts and strong durability.

**Example:**
```conf
# redis.conf
save 900 1            # RDB: save if 1 key changed in 900s
appendonly yes        # Enable AOF
appendfsync everysec  # Sync AOF to disk once per second
```

**Hindi Summary:**
Server restart hone par data na ude, iske liye Redis RDB snapshots aur AOF logs use karta hai.
RDB periodic backup leta hai (fast restart, thoda data loss risk), jabki AOF har write command record karta hai (zyada safe).
