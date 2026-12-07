# Q42. What are Models in Node.js?

**Interview Answer (Simple):**
In Node.js with MongoDB, a Model is a class created from a Mongoose Schema that represents a database collection. While a Schema only defines the shape and rules of your data, the Model gives you ready-made methods to create, read, update, and delete records. For example, if you create a `User` model, Mongoose maps it to the `users` collection and lets you run commands like `User.find()` or `User.create()`.

**Key Points:**
- **Schema** = blueprint (fields, types, validation rules).
- **Model** = constructor/class built from that schema to talk to a collection.
- **Document** = one single record created from a Model.
- Models also let you attach hooks (like hashing passwords before saving).

**Example:**
```js
const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true }
});

const User = mongoose.model('User', userSchema);
await User.create({ name: 'Amit', email: 'amit@example.com' });
```

**Hindi Summary:**
Model ek class hoti hai jo Mongoose Schema se banti hai aur database ke ek collection ko represent karti hai.
Schema sirf data ka structure batata hai, jabki Model humein `create()`, `find()`, aur `delete()` jaise CRUD methods deta hai.
Jaise `User` model automatically MongoDB ke `users` collection se jud jaata hai.
