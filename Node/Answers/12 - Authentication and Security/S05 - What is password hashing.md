# S5. What is password hashing?

**Interview Answer (Simple):**
Password hashing means turning a plain-text password into a fixed-length, unreadable string using a one-way algorithm.
Unlike encryption, hashing cannot be reversed back to the original password.
When a user logs in, we hash the password they typed and compare it with the hash saved in the database.

**Key Points:**
- One-way process: even developers or hackers with DB access cannot read the real password.
- Always add a random **salt** (extra random text) so identical passwords give different hashes.
- Salting protects against precomputed rainbow table attacks.
- Use slow password-hashing algorithms like **bcrypt** or **Argon2**, never MD5 or SHA-1.

**Example:**
```text
1. Register: "pass123" + random salt -> "$2b$10$N9qo..." (stored in DB)
2. Login:    user enters "pass123"
3. Server:   hashes input and compares with stored hash
4. Result:   true -> login success (original password is never stored)
```

**Hindi Summary:**
Password hashing ka matlab hai password ko ek unreadable one-way string mein badalna jise wapas decode nahi kiya ja sakta.
Ismein random salt bhi milaya jaata hai taaki same password ka hash har user ke liye alag bane.
Login ke waqt naye input ka hash DB ke hash se match kiya jaata hai.
