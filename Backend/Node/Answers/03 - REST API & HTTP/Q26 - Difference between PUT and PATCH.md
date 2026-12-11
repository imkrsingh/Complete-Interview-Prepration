# Q26. What is the difference between PUT and PATCH?

**Interview Answer (Simple):**
Both PUT and PATCH update existing data, and the difference is how much they change. PUT replaces the whole record with what you send, so any missing fields can get erased or reset. PATCH only updates the specific fields you send and leaves everything else unchanged. So to change just a user's name, use PATCH; to replace the whole user profile, use PUT.

**Key Points:**
- **PUT (full replace):** Sends the complete object; missing fields are cleared or overwritten.
- **PATCH (partial update):** Sends only the changed fields (like `{ "name": "Amit" }`).
- **Idempotent:** Calling `PUT` multiple times with the same data gives the exact same result; `PATCH` may not always be idempotent.
- **Use cases:** Use `PUT` for full edit forms and `PATCH` for quick edits like changing status or email.

**Example:**
| Feature | PUT | PATCH |
|---|---|---|
| What it updates | Whole resource | Only sent fields |
| Missing fields | Removed / reset | Left untouched |
| Idempotent | Yes | Not always |

**Hindi Summary:**
PUT poora record replace karta hai — agar koi field nahi bheji to wo hat ya reset ho sakti hai.
PATCH sirf wahi fields update karta hai jo aap bhejte ho, baaki data safe rehta hai.
Full form update ke liye PUT aur chhote single-field update ke liye PATCH use karte hain.
