# MF7. MongoDB Shell (mongosh) Common Commands

**Interview Answer (Simple):**
`mongosh` is the modern interactive JavaScript shell used to connect to a MongoDB server, run queries, and manage databases from the terminal.
Common navigation commands include `show dbs` to list databases, `use <db>` to switch databases, and `show collections` to see collections inside the current database.
For inspecting data and stats, we often use `db.<collection>.find()`, `db.stats()`, and `cls` to clear the terminal screen.

**Key Points:**
- `show dbs`: Lists all databases that have at least one document.
- `use <dbName>`: Switches to a database (creates it lazily when data is inserted).
- `db.createCollection("name")`: Explicitly creates a new collection (useful for options like capped collections or `$jsonSchema` validation; otherwise collections are created automatically on first insert).
- `show collections`: Lists all collections in the active database.
- `db.<col>.drop()` deletes a collection; `db.dropDatabase()` deletes the current database.

**Example:**
```js
show dbs
use myapp
db.createCollection("users")
show collections
db.users.find().pretty()
```

**Hindi Summary:**
`mongosh` MongoDB ka command-line shell hai jahan hum queries aur admin commands run karte hain.
Isme `show dbs`, `use <dbName>`, `show collections` aur `db.collection.find()` sabse zyada use hone wale basic commands hain.
