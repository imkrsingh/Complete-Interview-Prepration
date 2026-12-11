# D1. Designing Authentication Schema in PostgreSQL

**Interview Answer (Simple):**
A clean authentication schema separates core user identity, login credentials, and active refresh tokens or sessions. We store a unique email and a strong password hash (never plain text) using bcrypt or Argon2. Keeping refresh tokens in a separate table lets users log in from multiple devices and allows us to revoke individual sessions on logout.

**Key Points:**
- Use `CITEXT` or lowercase `email` with a `UNIQUE` constraint to avoid case-duplicate accounts.
- Store `password_hash` (nullable if OAuth/Google login is supported).
- Store hashed refresh tokens in a `sessions` table with `expires_at` and `revoked_at`.
- Add `role` or a separate `user_roles` table for authorization.

**Example:**
```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT
);
CREATE TABLE refresh_tokens (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
  token_hash TEXT NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL
);
```

**Hindi Summary:**
Auth schema mein `users` table mein unique email aur hashed password rakhte hain (plain password kabhi nahi). Multi-device login aur logout support ke liye `refresh_tokens` ya `sessions` ki alag table banate hain.
