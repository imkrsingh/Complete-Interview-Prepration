# PR3. How do you implement Login and Registration?

**Interview Answer (Simple):**
In my project, for registration, we validate the email and password first, check if the email already exists, and save only allowed fields.
We hash the password using `bcrypt` inside a Mongoose pre-save hook so plain passwords are never stored.
For login, we fetch the user along with the hidden password hash, verify it with `bcrypt.compare`, and return one generic error if anything fails.
Once verified, we issue a short-lived access token and store the refresh token in an `httpOnly` cookie.

**Key Points:**
- **Input Validation:** Check required fields and password rules before touching the database.
- **No Mass Assignment:** Pick only safe fields like `name`, `email`, and `password` on signup.
- **Safe Login Check:** Fetch password with `.select('+password')` and return `"Invalid email or password"` on failure.
- **Brute-Force Protection:** Apply strict rate limiting on `/login` and `/register` routes.

**Example:**
```js
const user = await User.findOne({ email }).select('+password');
if (!user || !(await bcrypt.compare(password, user.password))) {
  throw new AppError('Invalid email or password', 401);
}
const accessToken = signAccessToken(user);
```

**Hindi Summary:**
Registration mein pehle input validate karke duplicate email check karte hain aur password ko `bcrypt` se hash karke save karte hain.
Login mein `.select('+password')` se hash mangwa kar `bcrypt.compare` karte hain aur galat details par ek hi generic 401 error dete hain.
Verify hone ke baad access token aur `httpOnly` cookie mein refresh token bhejte hain.
