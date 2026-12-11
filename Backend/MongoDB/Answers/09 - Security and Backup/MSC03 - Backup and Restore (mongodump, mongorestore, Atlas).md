# MSC3. Backup and Restore (mongodump, mongorestore, Atlas)

**Interview Answer (Simple):**
For smaller databases or manual exports, MongoDB provides `mongodump` to create a binary BSON backup and `mongorestore` to load it back. For large production databases, `mongodump` can add heavy read load and only captures a point-in-time snapshot unless `--oplog` is used. That is why production teams prefer MongoDB Atlas Continuous Cloud Backup or filesystem/disk snapshots, which support fast Point-in-Time Recovery (PITR) to any exact second.

**Key Points:**
- `mongodump` exports BSON + metadata; `mongorestore` imports it (much faster and type-safe vs JSON/CSV).
- Use `--oplog` with `mongodump` on replica sets to get a consistent point-in-time snapshot.
- Atlas Continuous Backup takes snapshots plus oplog tails for Point-in-Time Recovery (PITR).
- Always test restores periodically in a staging environment — an untested backup is not a backup.

**Example:**
```bash
# Consistent replica-set backup and restore using mongodump / mongorestore
mongodump --uri="mongodb://user:pass@host:27017/shop" --oplog --out=./backup
mongorestore --uri="mongodb://user:pass@host:27017" --oplogReplay ./backup
```

**Hindi Summary:**
Chhote DB ya manual export ke liye `mongodump` (BSON backup) aur `mongorestore` use karte hain, aur consistent backup ke liye `--oplog` lagate hain. Badi production apps me MongoDB Atlas Continuous Backup ya disk snapshots use hote hain jinse kisi bhi exact second par Point-in-Time Recovery ho sakti hai.
