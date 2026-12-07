# Q35. What is the difference between Authentication and Authorization?

**Interview Answer (Simple):**
Authentication checks who you are, while authorization checks what you are allowed to do. Think of an office building: showing your ID at the gate is authentication, and which rooms your keycard opens is authorization. Authentication happens first via login or a token, and failing it returns `401 Unauthorized`. Authorization runs afterward by checking roles or ownership, and failing it returns `403 Forbidden`.

**Key Points:**
- **Order:** Authentication always comes first; authorization runs only after the user is identified.
- **Status codes:** Return `401` when not logged in (authentication), and `403` when logged in but denied access (authorization).
- **Middleware flow:** Usually split into two middlewares, like `app.delete('/users/:id', auth, authorize('admin'), handler)`.
- **Common types:** Role-based (RBAC like admin/user) and ownership checks (only edit your own post).

**Example:**
| Aspect | Authentication | Authorization |
|---|---|---|
| Question | Who are you? | What can you do? |
| Failure code | `401 Unauthorized` | `403 Forbidden` |
| Example | Login with email & password | Only `admin` can delete users |

**Hindi Summary:**
Authentication batata hai "aap kaun ho" (login/token check), aur Authorization batata hai "aap kya kar sakte ho" (role/permission).
Auth fail hone par `401 Unauthorized` aur permission fail hone par `403 Forbidden` bhejte hain.
Express mein pehle `auth` middleware chalta hai, phir `authorize('admin')` jaisa permission middleware.
