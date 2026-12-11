# MD2. Many-to-Many Relationships in MongoDB

**Interview Answer (Simple):**
In a many-to-many relationship, items in two collections can link to multiple items in each other, like students and courses. In MongoDB, we usually handle this by storing an array of `ObjectId` references on one or both sides. If the relationship itself has extra details like enrollment date or grade, we create a separate junction collection in the middle.

**Key Points:**
- **Array of IDs:** Store `courseIds: [...]` inside `students` (or both sides).
- **Junction collection:** Best when the link has its own fields (e.g., `enrolledAt`, `grade`).
- Avoid unbounded arrays; keep array sizes reasonable so documents stay small.
- Use `$lookup` or `populate()` in Mongoose to fetch the linked details.

**Example:**
```js
// Student with array of Course IDs
{ _id: "s1", name: "Riya", courseIds: ["c1", "c2"] }

// Junction collection (when link has extra fields)
{ studentId: "s1", courseId: "c1", grade: "A", enrolledAt: "2026-01-10" }
```

**Hindi Summary:**
Many-to-many ke liye hum ek ya dono documents mein `ObjectId` ka array rakh sakte hain, jaise student ke andar `courseIds`.
Agar relation mein extra info bhi save karni ho (jaise grade ya date), toh beech mein ek alag junction collection bana lete hain.
