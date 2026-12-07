# MP2. Implementing Soft Delete with Partial Unique Index

**Interview Answer (Simple):**
Soft delete means we mark a record as deleted using `isDeleted: true` or `deletedAt` instead of removing it from the database. The main problem is a normal unique index on `email` will block a user from signing up again with the same email after deleting their account. To solve this, I create a partial unique index that only enforces uniqueness when `isDeleted` is `false`.

**Key Points:**
- Add `isDeleted: { type: Boolean, default: false }` and `deletedAt: Date` to the schema.
- Use `partialFilterExpression: { isDeleted: false }` on the unique index for `email`.
- Always include `isDeleted: false` in `find` queries or use a Mongoose `pre(/^find/)` hook.
- Deleted users stay in the DB for audit logs, while active users keep unique emails.

**Example:**
```js
userSchema.index(
  { email: 1 },
  { unique: true, partialFilterExpression: { isDeleted: false } }
);
userSchema.pre(/^find/, function () {
  if (!this.getOptions().includeDeleted) this.where({ isDeleted: false });
});
```

**Hindi Summary:**
Soft delete me data delete nahi karte, bas `isDeleted: true` mark karte hain.
Partial unique index lagane se sirf active (`isDeleted: false`) users ka email unique rehta hai, aur deleted email se naya signup ho sakta hai.
