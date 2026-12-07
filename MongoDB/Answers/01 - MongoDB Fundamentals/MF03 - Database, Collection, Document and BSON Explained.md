# MF3. Database, Collection, Document and BSON Explained

**Interview Answer (Simple):**
In MongoDB, a Database is the top-level container that holds multiple Collections, just like a database holds tables in SQL.
A Collection is a group of related Documents, similar to a table, and a Document is a single record stored as key-value pairs like a JSON object.
Under the hood, MongoDB stores these documents in BSON, which stands for Binary JSON, because it is faster to parse and supports extra data types like Dates and ObjectIds.

**Key Points:**
- Database: Top-level namespace isolating collections and indexes.
- Collection: Group of documents (no strict schema enforced by default).
- Document: Basic unit of data, formatted as field-value pairs (max 16 MB).
- BSON: Binary encoding of JSON that adds speed and types like `Date` and `ObjectId`.

**Example:**
```js
use shopDB; // Switch to or create Database
db.products.insertOne({ // 'products' is Collection, {} is Document
  name: "Keyboard",
  price: 1500,
  createdAt: new Date() // BSON Date type
});
```

**Hindi Summary:**
MongoDB mein Database sabse upar hota hai, uske andar Collections hoti hain (jaise SQL tables), aur collection ke andar Documents hote hain (jaise rows).
MongoDB documents ko BSON (Binary JSON) format mein save karta hai jo fast hota hai aur Date, ObjectId jaise extra types support karta hai.
