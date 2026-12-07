# SQL1. What is the difference between SQL and NoSQL?

**Interview Answer (Simple):**
SQL databases store data in structured tables with fixed rows and columns, like an Excel sheet.
NoSQL databases store data in flexible formats like JSON documents, key-value pairs, or graphs without a strict schema.
SQL is great when relationships and data consistency matter, such as banking or order systems.
NoSQL is great when data changes often or you need to scale quickly across many servers.

**Key Points:**
- **Structure:** SQL uses tables with a fixed schema; NoSQL uses flexible documents or key-value pairs.
- **Scaling:** SQL usually scales vertically (bigger machine); NoSQL scales horizontally (more servers).
- **Queries:** SQL uses standard Structured Query Language; NoSQL uses database-specific APIs.
- **Examples:** SQL (PostgreSQL, MySQL) vs. NoSQL (MongoDB, Redis).

**Example:**
```sql
-- SQL: fixed table structure
SELECT id, name, email FROM users WHERE id = 1;
```
```json
// NoSQL (MongoDB): flexible JSON document
{ "_id": 1, "name": "Asha", "skills": ["Node", "SQL"] }
```

**Hindi Summary:**
SQL database mein data fixed tables (rows aur columns) mein store hota hai, jaise PostgreSQL ya MySQL.
NoSQL mein data flexible format (jaise JSON documents) mein hota hai, jaise MongoDB.
Jab data structure fixed ho aur relations strong chahiye toh SQL use karein, aur flexible/fast scaling ke liye NoSQL.
