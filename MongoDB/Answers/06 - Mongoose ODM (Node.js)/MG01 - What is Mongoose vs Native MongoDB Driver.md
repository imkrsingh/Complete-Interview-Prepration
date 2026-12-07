# MG1. What is Mongoose vs Native MongoDB Driver

**Interview Answer (Simple):**
The Native MongoDB Driver is the official low-level package for connecting Node.js to MongoDB with minimal overhead. Mongoose is an ODM (Object Data Modeling) library built on top of the native driver that adds schemas, validation, middleware hooks, and helper methods like `populate()`. Use Mongoose when you want structured models and faster development in business apps. Use the native driver when you need raw performance or completely dynamic schemas.

**Key Points:**
- Native Driver: Lightweight, schema-less, zero abstraction overhead, fastest raw speed.
- Mongoose ODM: Enforces schemas, type casting, built-in validation, virtuals, and hooks.
- Mongoose wraps the native driver, so you can still access raw collections via `Model.collection`.
- Most Express/Node.js REST APIs use Mongoose for structure and maintainability.

**Example:**
```js
import mongoose from "mongoose";

await mongoose.connect(process.env.MONGO_URI);
const User = mongoose.model("User", new mongoose.Schema({ name: String }));
const users = await User.find().lean();
```

**Hindi Summary:**
Native MongoDB driver lightweight aur fast hai, par usme koi fixed schema ya validation nahi hoti.
Mongoose ek ODM library hai jo driver ke upar schemas, validation, hooks aur `populate()` jaise features deti hai.
Structured Node.js APIs ke liye Mongoose aur raw high-speed queries ke liye native driver use karte hain.
