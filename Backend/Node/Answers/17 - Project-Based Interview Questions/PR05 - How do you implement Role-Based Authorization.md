# PR5. How do you implement Role-Based Authorization?

**Interview Answer (Simple):**
In my project, we separate authentication from authorization using two middlewares: `protect` and `authorize`.
First, `protect` verifies the JWT token, loads the user's current role, and attaches it to `req.user`, returning `401` if not logged in.
Then `authorize(...roles)` checks if `req.user.role` is allowed for that route and returns `403` if not.
Inside services, we also check record ownership so normal users can only edit or cancel their own data.

**Key Points:**
- **`401` vs `403`:** Return `401` when unauthenticated and `403` when the role lacks permission.
- **Fresh Role Check:** Read active status and role from DB/Redis in `protect` so bans take effect right away.
- **Route Protection:** Chain `protect` and `authorize('admin')` directly on sensitive routes.
- **Ownership Guard:** Verify `record.userId === req.user.id` in services to prevent IDOR attacks.

**Example:**
```js
router.delete('/:id', protect, authorize('admin'), productController.remove);
// In service for user-owned records:
if (order.userId.toString() !== req.user.id && req.user.role !== 'admin') {
  throw new AppError('Forbidden', 403);
}
```

**Hindi Summary:**
Pehle `protect` middleware JWT verify karke `req.user` set karta hai, warna `401` error deta hai.
Phir `authorize('admin')` role check karta hai aur permission na hone par `403` deta hai.
Service layer mein ownership check bhi lagate hain taaki koi doosre user ka record change na kar sake.
