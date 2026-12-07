# L6. Backup, Restore and PITR (pg_dump, pg_restore)

**Interview Answer (Simple):**
PostgreSQL has two main backup approaches: logical backups and physical backups. `pg_dump` creates a logical backup of a single database as SQL or a custom compressed file, and `pg_restore` restores it—great for migrations or smaller databases. For large production databases, **PITR** (Point-in-Time Recovery) combines a physical base backup (`pg_basebackup`) with archived WAL files so you can restore to any exact second, like right before an accidental `DROP TABLE`.

**Key Points:**
- `pg_dump -Fc` creates a custom-format dump that supports parallel restore with `pg_restore -j 4`.
- `pg_dumpall` backs up cluster-wide objects like roles/users and all databases together.
- **PITR** = `pg_basebackup` + continuous `archive_command` WAL archiving + `recovery_target_time`.
- Logical dumps are flexible across versions; physical/PITR backups are much faster for huge databases.

**Example:**
```bash
# Logical backup & parallel restore
pg_dump -Fc -U postgres mydb > mydb.dump
pg_restore -U postgres -d mydb -j 4 mydb.dump

# Physical base backup for PITR
pg_basebackup -h localhost -U replicator -D /var/lib/pg_backup -Fp -Xs -P
```

**Hindi Summary:**
`pg_dump` aur `pg_restore` logical backup ke liye hain — chhote databases aur version migration ke liye best.
Bade production systems me `PITR` use hota hai jisme `pg_basebackup` aur WAL archives milakar database ko kisi bhi exact second par restore kar sakte hain.
Jaise agar galti se table drop ho jaye, to PITR se usse 1 second pehle ka state wapas la sakte hain.
