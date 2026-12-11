# MG5. What is lean() and select() in Mongoose

**Interview Answer (Simple):**
By default, Mongoose queries return heavy Mongoose Documents with change tracking, getters, and methods like `.save()`. Calling `.lean()` tells Mongoose to return plain JavaScript objects instead, which makes read-only queries much faster and uses far less memory. Calling `.select()` chooses which fields to include or exclude from the database result. Using `.select()` and `.lean()` together is a standard best practice for fast GET APIs.

**Key Points:**
- `.lean()`: Skips document hydration, returning plain JSON-ready JS objects (faster, less RAM).
- With `.lean()`, you lose Mongoose instance methods, virtuals, and `.save()`.
- `.select("name email")`: Fetches only needed fields; `.select("-password")` excludes fields.
- Ideal for read-only list endpoints, dashboards, and high-traffic APIs.

**Example:**
```js
const users = await User.find({ active: true })
  .select("name email role")
  .lean();
```

**Hindi Summary:**
`.lean()` Mongoose document ki jagah plain JavaScript object return karta hai, jisse read queries fast aur lightweight hoti hain.
`.lean()` use karne par `.save()` aur virtuals kaam nahi karte, isliye yeh sirf read-only queries ke liye best hai.
`.select()` se hum sirf zaroori fields mangwate hain ya sensitive fields (jaise `-password`) exclude karte hain.
