# MD1. Embedded vs Referenced Documents (One-to-One, One-to-Many)

**Interview Answer (Simple):**
In MongoDB, you can store related data inside the same document (embedding) or in a separate collection linked by an ID (referencing). Embedding is great for one-to-one or small one-to-many data that you always read together, because you get everything in a single fast query. Referencing is better when the related data is huge, grows without limit, or is shared across many documents.

**Key Points:**
- **Embed:** Fast reads in one query; best for one-to-one and small one-to-few.
- **Reference:** Stores `ObjectId` pointers; best for one-to-many (large) and shared data.
- **Rule of thumb:** Data that is accessed together should be stored together.
- Referencing needs `$lookup` or a second query to join data.

**Example:**
```js
// Embedded (One-to-Few)
{ name: "Amit", addresses: [{ city: "Delhi", pin: "110001" }] }

// Referenced (One-to-Many)
{ _id: ObjectId("..."), userId: ObjectId("u1"), total: 500 }
```

**Hindi Summary:**
Agar data chhota hai aur hamesha saath padha jaata hai, toh usse ek hi document mein embed kar dete hain — ek query mein sab mil jaata hai.
Agar data bahut bada hai ya baar-baar badhta rehta hai, toh alag collection mein rakh ke `ObjectId` se reference karte hain.
