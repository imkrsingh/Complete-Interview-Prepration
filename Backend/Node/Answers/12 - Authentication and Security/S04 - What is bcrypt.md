# S4. What is bcrypt?

**Interview Answer (Simple):**
`bcrypt` is a popular library used to hash passwords safely before saving them in the database.
Unlike fast algorithms like SHA-256, `bcrypt` is intentionally slow and adds a random salt automatically to every password.
Because it is one-way and slow, attackers cannot easily reverse or brute-force passwords even if the database is leaked.

**Key Points:**
- One-way hashing: you cannot decrypt a bcrypt hash back to plain text.
- Built-in random salt: two identical passwords produce completely different hashes.
- Cost factor (salt rounds, like 10–12) controls how slow and secure the hash is.
- Always use `bcrypt.compare()` to check a login password against the stored hash.

**Example:**
```js
const bcrypt = require('bcrypt');

// Register: hash password with 10 salt rounds
const hash = await bcrypt.hash('MyPass123', 10);
// Login: compare plain password with saved hash
const isMatch = await bcrypt.compare('MyPass123', hash); // true
```

**Hindi Summary:**
`bcrypt` ek password hashing library hai jo password ko safe one-way hash mein badalti hai.
Ye jaan-boojh kar slow hoti hai aur har password mein random salt add karti hai.
Login par hum `bcrypt.compare()` se plain password aur DB wale hash ko match karte hain.
