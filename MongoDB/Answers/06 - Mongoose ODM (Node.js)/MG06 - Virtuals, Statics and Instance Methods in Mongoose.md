# MG6. Virtuals, Statics and Instance Methods in Mongoose

**Interview Answer (Simple):**
**Virtuals** are computed properties on a document that are not saved in MongoDB, like combining `firstName` and `lastName` into `fullName`. **Instance methods** live on individual documents (`user.comparePassword()`), so they have access to `this` as that specific record. **Statics** live on the Model itself (`User.findByEmail()`), so they are used for custom queries across the whole collection. Using all three keeps business logic clean and close to your data model.

**Key Points:**
- **Virtuals**: Derived fields not stored in DB; enable `{ virtuals: true }` in `toJSON` to send in APIs.
- **Instance Methods** (`schema.methods`): Called on a document; `this` is the document.
- **Statics** (`schema.statics`): Called on the Model; `this` is the Model.
- Never use arrow functions for methods, statics, or virtuals if you need `this`.

**Example:**
```js
userSchema.virtual("fullName").get(function () { return `${this.first} ${this.last}`; });
userSchema.methods.isAdult = function () { return this.age >= 18; };
userSchema.statics.findByEmail = function (email) { return this.findOne({ email }); };
```

**Hindi Summary:**
Virtuals aise computed fields hote hain jo DB mein save nahi hote, jaise `firstName + lastName` se `fullName`.
Instance methods ek single document par chalte hain (`doc.method()`), aur Statics poore Model par (`User.findByEmail()`).
Inme `this` use karne ke liye normal `function()` likhna chahiye, arrow function nahi.
