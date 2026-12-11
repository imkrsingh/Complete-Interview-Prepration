# M2. What is the difference between Schema and Model?

**Interview Answer (Simple):**
A Schema is just the blueprint that defines what fields a document will have, along with their types and validation rules.
A Model is the class created from that schema, and it is connected to a real MongoDB collection.
You cannot query the database using a Schema alone — you need a Model to run methods like `find()` or `create()`.
Think of it like this: Schema is the plan, Model is the factory, and Document is the actual record.

**Key Points:**
- **Schema** = defines structure, types, defaults, and validation (`new mongoose.Schema()`).
- **Model** = compiled from a schema (`mongoose.model('User', userSchema)`) and bound to a collection (`users`).
- **Model** provides all CRUD methods; a **Schema** has no database query methods.
- Calling `new User({...})` creates a **Document**, which is an instance of the Model.

**Example:**
```js
const userSchema = new mongoose.Schema({ name: String, age: Number }); // Blueprint
const User = mongoose.model('User', userSchema); // Bound to 'users' collection
const user = await User.create({ name: 'Amit', age: 25 }); // Document
```

**Hindi Summary:**
Schema sirf ek blueprint hai jo batata hai document mein kaunse fields aur rules honge.
Model usi schema se banta hai aur actual MongoDB collection par CRUD queries chalane ke kaam aata hai.
