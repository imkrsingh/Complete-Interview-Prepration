# MG3. Mongoose Middleware (pre and post Hooks)

**Interview Answer (Simple):**
Mongoose middleware, also called hooks, lets you run custom logic automatically before (`pre`) or after (`post`) certain operations like `save`, `find`, or `deleteOne`. A very common use case is hashing a user's password in a `pre("save")` hook before storing it in the database. Another common use is logging or cleaning up related records in a `post` hook. In modern Mongoose, `async` hooks simply return or throw errors without using `next()`.

**Key Points:**
- `pre` hooks run before an action (e.g., hash password, modify query filters).
- `post` hooks run after an action finishes (e.g., audit logging, cascade cleanup).
- Four hook types: Document (`save`), Query (`find`, `findOneAndUpdate`), Aggregate, and Model.
- Note: `findOneAndUpdate()` does **not** trigger `save` hooks—use `pre("findOneAndUpdate")` instead.

**Example:**
```js
userSchema.pre("save", async function () {
  if (!this.isModified("password")) return;
  this.password = await bcrypt.hash(this.password, 10);
});
```

**Hindi Summary:**
Mongoose hooks (`pre` aur `post`) kisi operation se pehle ya baad mein automatic code chalane ke liye hote hain.
Jaise `pre("save")` mein password hash karna ya `post("findOneAndDelete")` mein related data delete karna.
Modern `async` hooks mein `next()` pass nahi karte, bas `return` ya `throw` kar dete hain.
