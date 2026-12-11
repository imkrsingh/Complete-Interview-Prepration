# T5. How do you test Express APIs?

**Interview Answer (Simple):**
To test Express APIs properly, I first separate `app.js` from `server.js` so tests can import the Express app without starting the live server. Next, I connect to an isolated test database like `mongodb-memory-server`, clean the data after each test, and mock external APIs like email or Stripe. Using Jest and Supertest, I test each endpoint for the success case, validation errors (`400`), and auth rules (`401`/`403`), and confirm the database updated correctly.

**Key Points:**
- Separate `app.js` (routes & middleware) from `server.js` (DB connect + `app.listen`).
- Use an isolated test DB (`mongodb-memory-server` or test Docker DB) and clean up in `afterEach`.
- Mock external services (Stripe, SendGrid, S3) so tests run fast and offline.
- Test success cases (`200`/`201`), bad input (`400`), auth/roles (`401`/`403`), and not found (`404`).
- Assert both the HTTP response body and the actual database record.

**Example:**
```js
test('403 when normal user tries admin delete', async () => {
  await request(app)
    .delete('/api/products/123')
    .set('Authorization', `Bearer ${userToken}`)
    .expect(403);
});
```

**Hindi Summary:**
Express APIs test karne ke liye pehle `app.js` aur `server.js` alag karte hain aur `mongodb-memory-server` jaisa isolated test DB setup karte hain.
Phir Jest aur Supertest se success (`200`/`201`), validation errors (`400`), aur auth/role checks (`401`/`403`) test karte hain.
External services ko mock karte hain aur HTTP response ke saath database update bhi check karte hain.
