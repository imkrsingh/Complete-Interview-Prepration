# S6. How do you store passwords securely?

**Interview Answer (Simple):**
We never store plain-text or encrypted passwords; instead, we always hash them using a slow, salted algorithm like `bcrypt` or `argon2`.
In Node.js, we usually hash the password inside a Mongoose `pre('save')` hook before saving the user, and mark the password field so it is never returned in API responses.
We also enforce strong password rules and add rate limiting on login to block guessing attacks.

**Key Points:**
- Use `bcrypt` (cost 10–12) or `argon2` — never MD5, SHA-256, or plain text.
- Hash in one central place, like a `pre('save')` hook, only when the password changes.
- Hide the password hash from API output using `select: false` or `.select('-password')`.
- Combine with minimum length rules, HTTPS, and login rate limiting.

**Example:**
```js
userSchema.pre('save', async function () {
  if (!this.isModified('password')) return;
  this.password = await bcrypt.hash(this.password, 12);
});
```

**Hindi Summary:**
Passwords ko kabhi plain text ya encrypted form mein nahi, balki hamesha `bcrypt` ya `argon2` se hash karke store karna chahiye.
Mongoose ke `pre('save')` hook mein password hash karein aur API response mein password field kabhi wapas na bhejein.
Saath mein strong password policy aur login rate limiting zaroor lagayein.
