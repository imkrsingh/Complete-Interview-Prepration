# MF1. What is MongoDB and why use it

**Interview Answer (Simple):**
MongoDB is a popular open-source NoSQL database that stores data in flexible, JSON-like documents instead of rigid tables.
Unlike SQL databases, you do not need to define a fixed schema before inserting data, so different documents in the same collection can have different fields.
We use MongoDB when our app handles unstructured or fast-changing data, needs rapid development, or must scale horizontally across multiple servers.

**Key Points:**
- Document-oriented NoSQL database storing data in BSON (Binary JSON) format.
- Flexible schema makes it easy to evolve data models without complex migrations.
- Built-in horizontal scaling through sharding and high availability via replica sets.
- Maps naturally to JavaScript/Node.js objects, speeding up backend development.

**Example:**
```js
db.users.insertOne({
  name: "Rahul",
  role: "developer",
  skills: ["Node.js", "MongoDB"]
});
```

**Hindi Summary:**
MongoDB ek NoSQL document database hai jo data ko JSON jaise documents mein store karta hai, bina fixed table schema ke.
Jab data structure baar-baar change ho ya app ko fast scale karna ho, tab MongoDB best choice hota hai.
