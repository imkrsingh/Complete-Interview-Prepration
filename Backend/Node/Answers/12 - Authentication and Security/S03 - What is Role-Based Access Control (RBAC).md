# S3. What is Role-Based Access Control (RBAC)?

**Interview Answer (Simple):**
Role-Based Access Control, or RBAC, means giving permissions to roles instead of individual users.
For example, we create roles like `admin`, `editor`, and `user`, and assign each role what it is allowed to do.
Then each user gets a role, and Express middleware checks that role before letting them access a route.

**Key Points:**
- Permissions belong to roles (like `admin` or `user`), not directly to each person.
- Users are assigned one or more roles stored in the database and JWT.
- Middleware checks `req.user.role` and returns `403 Forbidden` if unauthorized.
- It makes managing permissions simple as the app and team grow.

**Example:**
```js
const allowRoles = (...roles) => (req, res, next) => {
  if (!roles.includes(req.user.role)) return res.status(403).json({ message: 'Forbidden' });
  next();
};
router.delete('/users/:id', auth, allowRoles('admin'), deleteUser);
```

**Hindi Summary:**
RBAC mein permissions seedhe user ko nahi balki role ko di jaati hain, jaise `admin` ya `user`.
Har user ko ek role milta hai aur middleware check karta hai ki us role ko route access karne ki permission hai ya nahi.
Agar permission nahi hai, to server `403 Forbidden` bhej deta hai.
