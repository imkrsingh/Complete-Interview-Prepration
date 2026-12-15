# PP11. Python Security Best Practices (hashlib, bcrypt, secrets and Injection)

**Interview Answer (Simple):**
Python security starts with choosing the right primitive for each job: use **`hashlib`** (e.g., SHA-256) for fast integrity checks and checksums, **`bcrypt`** (or Argon2) with per-user salts and work factors for password hashing, and **`secrets`** (instead of `random`) for cryptographically secure tokens, OTPs, and API keys. To prevent **injection attacks**, never build SQL queries or shell commands with string formatting (`f"..."` or `+`)—use parameterized SQL queries and `subprocess.run([...], shell=False)`. Finally, keep secrets out of source code using environment variables or secret managers, and validate/sanitize untrusted inputs at API boundaries.

**Key Points:**
- **`hashlib` vs `bcrypt`:** `hashlib.sha256` is intentionally fast (vulnerable to GPU brute-force for passwords); `bcrypt`/`argon2` are slow, salted, and memory/CPU-hardened specifically for passwords.
- **`secrets` vs `random`:** `random` uses Mersenne Twister (predictable if state is observed); `secrets` uses the OS CSPRNG (`/dev/urandom` / `CryptGenRandom`) and provides `secrets.token_urlsafe()` and `secrets.compare_digest()` (constant-time comparison to prevent timing attacks).
- **SQL & Command Injection:** Always pass parameters separately (`cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))`) and avoid `shell=True` in `subprocess`; avoid `eval()`, `exec()`, and `pickle.loads()` on untrusted data.
- **Config & Dependency Hygiene:** Never hardcode credentials, validate inputs (e.g., Pydantic), and audit dependencies regularly (`pip-audit`).

**Example:**
```python
import hashlib
import hmac
import secrets
import sqlite3

# 1. Cryptographically secure token & constant-time comparison
api_token = secrets.token_urlsafe(32)
provided_token = api_token
is_valid_token = secrets.compare_digest(api_token, provided_token)

# 2. Password hashing: use bcrypt/argon2 in production; stdlib fallback is hashlib.scrypt / pbkdf2_hmac
salt = secrets.token_bytes(16)
password_hash = hashlib.pbkdf2_hmac("sha256", b"StrongPass!123", salt, iterations=310_000)
# Verify password safely with constant-time compare_digest
verify_hash = hashlib.pbkdf2_hmac("sha256", b"StrongPass!123", salt, iterations=310_000)
password_ok = hmac.compare_digest(password_hash, verify_hash)

# 3. Fast integrity checksum with hashlib (for files/payloads, NOT passwords)
payload_checksum = hashlib.sha256(b"important-data").hexdigest()

# 4. Preventing SQL Injection using parameterized queries
conn = sqlite3.connect(":memory:")
cur = conn.cursor()
cur.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, username TEXT)")
cur.execute("INSERT INTO users (username) VALUES (?)", ("alice",))

malicious_input = "' OR '1'='1"
# SAFE: parameterized query treats malicious_input as literal data, not SQL syntax
rows = cur.execute("SELECT * FROM users WHERE username = ?", (malicious_input,)).fetchall()

print("Token valid:", is_valid_token)
print("Password valid:", password_ok)
print("SQL injection rows returned:", rows)
# Output:
# Token valid: True
# Password valid: True
# SQL injection rows returned: []
```

**Hindi Summary:**
Python security mein har kaam ke liye sahi tool zaroori hai: file/data integrity ke liye **`hashlib`**, passwords ke liye slow salted hashing (**`bcrypt`** ya `pbkdf2_hmac`/`argon2`), aur secure tokens/OTPs ke liye **`secrets`** module (`random` nahi) use karein. SQL aur command injection rokne ke liye kabhi f-string se query mat banayein—hamesha parameterized queries aur `subprocess` mein `shell=False` use karein, aur untrusted data par `eval()`/`pickle.loads()` se bachein.
