# Q43. What are the different types of Models?

**Interview Answer (Simple):**
In interviews, "types of models" usually means how we structure data in Mongoose, or database models in general. In Mongoose, the two main patterns are **Embedded models**, where child data lives inside the parent document, and **Referenced models**, where one document stores the `ObjectId` of another. Mongoose also has **Discriminator models** for sharing one collection across related types. On the database side, common models are Relational (tables), Document (JSON), Key-Value, and Graph.

**Key Points:**
- **Embedded (Subdocument):** Best when child data belongs only to one parent (like order items).
- **Referenced (`ObjectId` + `ref`):** Best when data is shared or grows large (like a post's author).
- **Discriminator:** Multiple schemas sharing one MongoDB collection using a type key.
- **Database Models:** Relational (MySQL), Document (MongoDB), Key-Value (Redis), Graph (Neo4j).

**Example:**
```js
const userSchema = new mongoose.Schema({
  name: String,
  address: { city: String, pin: String },                         // Embedded
  orders: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Order' }] // Referenced
});
```

**Hindi Summary:**
Mongoose mein mainly do model patterns hote hain: **Embedded** (data ek hi document ke andar) aur **Referenced** (`ObjectId` se dusre collection ko link karna).
Agar data sirf parent ka hissa hai to embed karo, aur agar shared ya bada hai to reference use karo.
Database level par Relational, Document, Key-Value, aur Graph models hote hain.
