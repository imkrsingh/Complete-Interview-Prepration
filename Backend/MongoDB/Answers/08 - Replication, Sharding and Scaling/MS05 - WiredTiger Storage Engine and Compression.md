# MS5. WiredTiger Storage Engine and Compression

**Interview Answer (Simple):**
WiredTiger is MongoDB's default storage engine that manages how data is stored in memory and on disk. It uses document-level concurrency control instead of locking the whole database or collection, so many clients can write to different documents at the same time. It also compresses both collection data (Snappy by default, or zstd) and indexes (prefix compression) to save disk space and reduce disk I/O.

**Key Points:**
- Uses an internal cache (by default ~50% of RAM minus 1 GB) plus the OS filesystem cache.
- Document-level locking gives much higher write concurrency than the old MMAPv1 engine.
- Uses checkpoints every 60 seconds and a Write-Ahead Log (journal) for crash recovery.
- Snappy gives fast compression; `zstd` gives higher compression ratio at slightly more CPU cost.

**Example:**
```js
// Check WiredTiger cache stats in mongosh
const status = db.serverStatus().wiredTiger.cache;
print("Bytes in cache:", status["bytes currently in the cache"]);
```

**Hindi Summary:**
WiredTiger MongoDB ka default storage engine hai jo document-level locking deta hai, matlab alag-alag documents par ek saath writes ho sakte hain. Yeh data ko Snappy/zstd aur indexes ko prefix compression se compress karke disk space aur I/O dono bachata hai.
