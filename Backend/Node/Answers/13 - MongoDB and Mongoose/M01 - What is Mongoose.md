# M1. What is Mongoose?

**Interview Answer (Simple):**
Mongoose is an ODM (Object Data Modeling) library that connects Node.js to MongoDB.
MongoDB is schema-less by default, so Mongoose adds structure with schemas, types, and validation.
It also gives us models with easy methods like `find()` and `create()`, plus hooks and `populate()`.
In short, MongoDB stores the data, and Mongoose manages the rules and queries in Node.js.

**Key Points:**
- **ODM library** for Node.js and MongoDB.
- Enforces **schemas, types, and validation** on collections.
- Supports **middleware hooks** (e.g., `pre('save')` to hash passwords).
- `unique: true` creates an index (duplicate throws error `11000`), not a validator.

**Example:**
```js
const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true }
});
const User = mongoose.model('User', userSchema);
```

**Hindi Summary:**
Mongoose Node.js aur MongoDB ke liye ek ODM library hai jo schema aur validation add karti hai.
Isse CRUD queries, hooks aur relations handle karna bahut easy ho jaata hai.
