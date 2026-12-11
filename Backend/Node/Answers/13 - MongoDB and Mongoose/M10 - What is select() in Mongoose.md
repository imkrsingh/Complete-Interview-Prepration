# M10. What is select() in Mongoose?

**Interview Answer (Simple):**
`.select()` lets you choose exactly which fields to include or exclude in a Mongoose query result.
Instead of fetching an entire large document, you only pull the fields your API actually needs.
This reduces network traffic, saves memory, and protects sensitive fields like `password` from being sent by mistake.
You can pass space-separated field names like `'name email'`, or put a minus sign like `'-password'` to hide a field.

**Key Points:**
- Include fields with `'name email'` (`_id` is included by default unless you add `-_id`).
- Exclude fields with `'-password -__v'` (do not mix include and exclude except `_id`).
- Set `select: false` in the schema to hide sensitive fields by default, and use `.select('+password')` for login.
- Works on `.populate('author', 'name')` too so joined data stays small.

**Example:**
```js
const users = await User.find().select('name email -_id').lean();
const loginUser = await User.findOne({ email }).select('+password');
```

**Hindi Summary:**
`.select()` batata hai ki query result mein kaunse fields rakhne hain aur kaunse hatane hain (projection).
Ye bandwidth bachata hai aur `password` jaise sensitive fields ko leak hone se rokta hai.
