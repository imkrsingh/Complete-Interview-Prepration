# MG2. Schema vs Model vs Document in Mongoose

**Interview Answer (Simple):**
In Mongoose, a **Schema** is the blueprint that defines the structure, data types, defaults, and validation rules of your data. A **Model** is a class compiled from that schema, which gives you methods like `find()`, `create()`, and `updateOne()` to talk to a MongoDB collection. A **Document** is a single instance of a Model representing one record in the collection. Think of Schema as the blueprint, Model as the factory, and Document as the product.

**Key Points:**
- **Schema**: Defines fields, types, validators, indexes, and hooks (`new mongoose.Schema(...)`).
- **Model**: Wraps the schema and maps to a MongoDB collection (`mongoose.model("User", userSchema)`).
- **Document**: One actual record created from a Model (`new User({ name: "Ali" })`).
- Documents have built-in instance methods like `.save()` and change tracking.

**Example:**
```js
const userSchema = new mongoose.Schema({ name: { type: String, required: true } });
const User = mongoose.model("User", userSchema); // Model
const doc = new User({ name: "Aarav" });         // Document
await doc.save();
```

**Hindi Summary:**
Schema ek blueprint hai jo batata hai document mein kaunse fields aur validation rules honge.
Model schema se bana class hai jisse hum database queries (`find`, `create`) chalate hain.
Document ek single record hota hai jo Model ka instance hota hai aur `.save()` se DB mein store hota hai.
