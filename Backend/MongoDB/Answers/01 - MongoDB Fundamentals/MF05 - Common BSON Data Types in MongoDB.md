# MF5. Common BSON Data Types in MongoDB

**Interview Answer (Simple):**
Because MongoDB uses BSON instead of plain JSON, it supports standard JSON types along with several extra types needed for real applications.
The most common types are String, Number (Int32, Int64, Double, Decimal128), Boolean, Array, and Embedded Object.
Beyond JSON, BSON also provides `ObjectId` for unique IDs, `Date` for timestamps, `Null`, and `BinData` for storing binary files or buffers.

**Key Points:**
- `String`, `Boolean`, `Array`, `Object` (embedded documents), and `Null`.
- Numbers: `Int32`, `Int64` (Long), `Double`, and `Decimal128` (for exact money values).
- `ObjectId`: 12-byte unique document identifier.
- `Date`: Stores UTC milliseconds since Unix epoch; `BinData` stores binary data.

**Example:**
```js
db.invoices.insertOne({
  _id: new ObjectId(),          // ObjectId
  customer: "Priya",            // String
  paid: true,                   // Boolean
  amount: NumberDecimal("99.50"), // Decimal128
  issuedAt: new Date()          // Date
});
```

**Hindi Summary:**
BSON mein normal JSON types (String, Number, Boolean, Array, Object) ke saath-saath `ObjectId`, `Date`, `Decimal128` aur `BinData` jaise extra data types milte hain.
Paise ya exact calculation ke liye `Decimal128` aur timestamps ke liye `Date` type use karna best rehta hai.
