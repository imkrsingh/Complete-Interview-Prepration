# Q33. What is JWT?

**Interview Answer (Simple):**
JWT stands for JSON Web Token, which is a digitally signed token used to prove a user's identity. It works like a tamper-proof ID card holding small data like user ID and role, signed with the server's secret key. Anyone can decode and read the data inside because it is signed, not encrypted—so never put secrets or passwords in it. If anyone changes the token, the signature check fails immediately.

**Key Points:**
- **Three parts (`header.payload.signature`):** Header (algorithm), Payload (user data/expiry), Signature (anti-tamper check).
- **Signed, not encrypted:** Anyone can read the payload, so always use HTTPS and avoid storing sensitive secrets.
- **Stateless:** The server does not need to store the token in a database to verify it.
- **Short expiry:** Keep access tokens short-lived (like 15 minutes) and pair them with refresh tokens.

**Example:**
```js
const jwt = require('jsonwebtoken');
const token = jwt.sign({ id: user._id, role: user.role }, process.env.JWT_SECRET, {
  expiresIn: '15m'
});
```

**Hindi Summary:**
JWT ek digitally signed token hai jiske 3 parts hote hain: `header.payload.signature`.
Ye encrypted nahi hota sirf signed hota hai, matlab data sab padh sakte hain par koi badal nahi sakta.
Server ko isse DB mein store karne ki zarurat nahi padti, par password jaise secrets payload mein kabhi mat daalo.
