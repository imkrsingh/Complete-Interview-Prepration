# F2. Difference between Database, Schema and Table

**Interview Answer (Simple):**
A Database is the top-level container that holds everything for a project, like users, permissions, and data. Inside a database, a Schema acts like a folder that groups related tables together so names do not clash. A Table is the actual grid of rows and columns where your data is stored.

**Key Points:**
- **Database:** Highest level of isolation; connections are made to one specific database at a time.
- **Schema:** A logical namespace inside a database (PostgreSQL uses `public` as the default schema).
- **Table:** Lives inside a schema and stores records in rows and fields in columns.
- **Analogy:** Database = House, Schema = Rooms, Table = Cupboards inside the rooms.

**Example:**
```sql
CREATE SCHEMA sales;

CREATE TABLE sales.orders (
  id INT PRIMARY KEY,
  amount NUMERIC(10, 2)
);
```

**Hindi Summary:**
Database sabse bada container hai jisme poora project ka data rehta hai. Uske andar Schema ek folder ki tarah hota hai jo tables ko organize karta hai (default `public` hota hai), aur Table woh asli jagah hai jahan rows aur columns mein data store hota hai.
