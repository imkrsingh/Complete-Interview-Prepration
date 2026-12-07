# S2. How does Refresh Token work?

**Interview Answer (Simple):**
When a user logs in, the server gives them a short access token and a long refresh token, and saves the refresh token in the database.
When the access token expires, the client sends the refresh token to a `/refresh` endpoint.
The server checks the token against the database and, if it is valid, sends back a fresh access token.

**Key Points:**
- Login returns both tokens; refresh token is stored hashed in the database.
- Client uses the access token for normal API calls until it gets a `401` error.
- Client calls `/refresh` to get a fresh access token without re-entering the password.
- On logout or suspicious activity, deleting the DB record immediately blocks future refreshes.

**Example:**
```js
app.post('/auth/refresh', async (req, res) => {
  const user = verifyRefreshToken(req.cookies.refreshToken);
  const exists = await RefreshToken.findOne({ userId: user.id });
  if (!exists) return res.sendStatus(401);
  res.json({ accessToken: createAccessToken(user.id) });
});
```

**Hindi Summary:**
Login par server do token deta hai — access token aur refresh token, aur refresh token DB mein save hota hai.
Jab access token expire hota hai, client `/refresh` call karke naya access token le leta hai.
Logout par server DB se refresh token hata deta hai, jisse session turant band ho jaata hai.
